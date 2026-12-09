(client-guidance-type-registries)=
# Document Types and Type Registries

A **document** carries untyped data that can take any finite value of the Smithy
data model. A **type registry** maps shape IDs to the information a client needs
to build the data object for that shape. Together they let a client receive an
untyped value, find out which shape it represents from a discriminator, and
convert it into a typed data object without prior knowledge of the shape when the
client was generated.

This page builds on [schemas and serialization](schemas.md) and uses its terms.
Read that page first.

The Java-like interfaces in this section are illustrative behavioral contracts,
not mandatory source-compatible APIs. Implementations may adapt names, types,
synchronous or asynchronous execution, mutability, and lifecycle management to
the idioms of their language while preserving the behavior described here.

## Terms

- **Document.** Untyped data that can take any finite value of the Smithy data
  model. Unless qualified, "document" on this page means the extended document
  type described below, which includes blob and timestamp values.
- **Discriminator.** An indicator on a document of the specific non-document type
  it represents. For example, a JSON response whose `__type` member holds an
  absolute or relative shape ID has a discriminator.
- **Type registry.** A lookup of the information needed to build a shape's data
  object, keyed by shape ID.
- **Data object.** An instance of the language type that represents a modeled
  structure: a class instance, a record, or an untyped dictionary or map.

## Goals

A document should be convertible to and from a modeled structure as if the
structure had been used directly. A client can call an operation that has a
document in its input or output and convert that document into a data object
whose type comes from a different package than the client. The client does not
need to know the type in advance.

```java
// A package that contains only a type and its schema. There is no client.
package org.animals;

public class Giraffe {
    public static final Schema SCHEMA = Schema.structureBuilder(ShapeId.from("org.animals#Giraffe"))
        .putMember("name", PreludeSchemas.STRING)
        .build();

    public String name;
}
```

```java
// Another package. The client has a listAnimals operation that returns a
// structure containing a list of documents.
package org.tourist;

import org.animals.Giraffe;

List<Document> animals = client.listAnimals().getList();

// The caller knows the type, for example from a discriminator, so it can
// convert each document to the type from the external package.
List<Giraffe> giraffes = animals.stream()
    .filter(isGiraffe)
    .map(animal -> animal.asShape(Giraffe.builder()))
    .toList();
```

A client should also be able to create a typed data object from its discriminator
alone by using the type registry of a package that contains its schema. This
supports deserializing errors without enumerating them, and operations that use
the document type.

## Documents

Earlier definitions of the document type represent only the JSON type system,
and so omit blobs and timestamps. A document should be extended to include
timestamp and blob values so that it can represent the entire Smithy data model.
A format whose data model has fewer types than Smithy still loses type
information when it serializes a document. The format-specific documents and
coercion rules below reduce that loss.

Any data object that has a type and a schema should be deserializable from a
document using the schema. The conversion from a document to a specific type
belongs to a method such as `asShape`.

Each client protocol that supports documents should implement document
serialization.

### Interface

A document should:

- Be serializable by shape serializers. If the serializer interface has a
  `writeDocument` method, use it.
- Provide methods that coerce the document to every type of the Smithy data model.
- Provide access to data by member name, and access to the map of member names to
  member values.
- Provide a method that converts it to the data object of a specific type.
- Store a shape discriminator, so that a structure document converts to the data
  object of its shape even when no other context is available.
- Retain, when received from a protocol, the information about that protocol that
  its schemas need. Traits such as `xmlName` and `jsonName` determine which
  members of the document the data object reads.
- Not be protocol-specific when it is created for serialization. The protocol's
  serializer applies all protocol-specific behavior.
- Iterate map entries in insertion order where possible. For a document created
  from serialized data, that is the order of the entries in the source data.

```java
public interface Document {
    // Converts a data object into a document. The data object and its schema know
    // which members to write, and a document serializer accepts those writes and
    // returns the new document.
    static Document of(SerializableShape dataObject);

    // Null if the document was not created from a more specific type.
    ShapeId discriminator();

    // See "Reporting the shape type of a document".
    ShapeType shapeType();

    // The "as" methods throw if the document does not match the requested type.
    boolean asBoolean();
    String asString();
    List<Document> asList();
    Map<String, Document> asMap();

    // Numeric accessors coerce a value to the requested type, following the
    // casting rules of the language.
    byte asByte();
    short asShort();
    int asInteger();
    long asLong();
    float asFloat();
    double asDouble();
    BigInteger asBigInteger();
    BigDecimal asBigDecimal();

    // JSON has no distinct blob or timestamp. A JSON document converts a string
    // or number value on request.
    byte[] asBlob();
    Instant asTimestamp();

    // Converts the document into a typed data object. The signature varies with
    // the language. See "Registry value type".
    <T> T asShape(ShapeBuilder<T> builder);

    // Null, or the language's equivalent, if the member does not exist.
    Document getMember(String memberName);
    List<String> getMemberNames();

    default void serialize(ShapeSerializer<?> serializer) {
        serializer.writeDocument(this);
    }
}
```

A language that does not use classes for documents should keep the same
information in whatever representation it uses.

### Documents received from a service

A document that arrives in a response carries context that it needs later for
serialization and conversion: the default namespace used to resolve relative
shape IDs in discriminators, and codec-specific details such as whether `jsonName`
and `timestampFormat` apply.

```json
{
  "__type": "org.namespace#Greeting",
  "greeting": "hello"
}
```

Here the discriminator is the value of `__type`, and the document is a map with
one member name, `greeting`, and one member value, `hello`.

Retain that context in format-specific document implementations. They handle the
protocol-specific traits and resolve relative shape IDs. Documents created for
serialization need no protocol information, so a client typically has one generic
family of documents for the serialization path and one family per format, such as
JSON documents, for the deserialization path.

```java
// Serialization path. No protocol information.
class Documents {
    record BooleanDocument(Schema schema, boolean value) implements Document {}
    record NumberDocument(Schema schema, Number value) implements Document {}
    record StringDocument(Schema schema, String value) implements Document {}
    record BlobDocument(Schema schema, byte[] value) implements Document {}
    record TimestampDocument(Schema schema, Instant value) implements Document {}
    record ListDocument(Schema schema, List<Document> values) implements Document {}
    record StringMapDocument(Schema schema, Map<String, Document> members) implements Document {}
    record StructureDocument(Schema schema, Map<String, Document> members)
        implements Document, SerializableStruct {}
}

// Deserialization path. Holds the settings of the format.
class JsonDocuments {
    record BooleanDocument(boolean value, JsonSettings settings) implements Document {}

    record StringDocument(String value, JsonSettings settings) implements Document {
        @Override
        public byte[] asBlob() {
            try {
                return Base64.getDecoder().decode(value);
            } catch (IllegalArgumentException e) {
                throw new SerializationException("Expected a base64 encoded blob value", e);
            }
        }

        @Override
        public Instant asTimestamp() {
            return TimestampResolver.readTimestamp(value, settings.defaultTimestampFormat());
        }
    }

    record NumberDocument(Number value, JsonSettings settings, Schema schema) implements Document {
        @Override
        public Instant asTimestamp() { /* number-based timestamp format */ }
    }
}

// Characteristics of the protocol, kept apart from the protocol so that JSON
// serde can be used without a client. A protocol can produce this object for
// its codecs, serializers, and deserializers.
public interface JsonSettings {
    boolean useJsonName();
    boolean useTimestampFormat();
    TimestampFormat defaultTimestampFormat();
    String defaultNamespace();
}
```

### Schemas for documents

Schemas apply to documents as they do to any other value. Every write call of a
shape serializer needs a schema, and a document write uses a schema from the
[Smithy prelude](https://smithy.io/2.0/spec/model.html#prelude), such as
`smithy.api#String` or `smithy.api#Boolean`, for its scalar values.

- For lists, create a schema with shape ID `smithy.api#Document`, type `list`, and
  a member schema of `smithy.api#Document`.
- For maps, create a schema with shape ID `smithy.api#Document`, type `map`, a key
  schema of `smithy.api#String`, and a value schema of `smithy.api#Document`.

A client that can serialize and deserialize documents without these schemas, for
example because its language is dynamically typed, can omit them.

### Structure and union coercion

A document should not provide `asStructure()` or `asUnion()` methods. A
structure or union is not complete without a schema, so conversion to one goes
through `asShape` and a schema or builder.

A structure document should coerce to a string-keyed map. Calling `asMap()` on a
structure document should return a map from member name to document value, using
the member names and not the `jsonName` or `xmlName` values.

### Number coercion

A numeric accessor such as `asInteger()` should convert from the actual numeric
type to the requested type automatically. It should ignore loss of precision, as
when it converts a float to an integer, and handle overflow in the way that is
idiomatic for the language. A language with fewer numeric types than Smithy can
expose only the accessors that correspond to its types.

### Format-specific coercion

A format whose data model has fewer types than Smithy can use a custom document
type to coerce values. For JSON:

1. Reading a string document as a blob should base64-decode the string and return
   the bytes.
2. Reading a string document as a timestamp should check that the deserializer is
   configured with a string-based timestamp format, such as `date-time`, and then
   parse the string with that format. A deserializer whose default format is
   `date-time` parses a string document with `date-time` when the caller reads it
   as a timestamp.
3. Reading a number document as a timestamp should check that the deserializer is
   configured with a number-based timestamp format, such as `epoch-seconds`, and
   then read the number with that format.

### Reporting the shape type of a document

A document that has no schema can match several shape types. The JSON value `0`
can be any Smithy numeric type without loss of precision. The `shapeType()`
method (or the equivalent) needs a convention for such values. It should not
report the smallest or the largest type, so `0` should not be reported as `byte`
or `bigDecimal`.

Report an ambiguous number as the first type in this list that holds the value
without loss of precision:

1. `integer`
2. `long`
3. `bigInteger`
4. `double`
5. `bigDecimal`

That means `byte`, `intEnum`, `short`, and `float` are skipped when a numeric
document value has no explicit schema.

### Typed documents

A data object of any specific shape can be converted to and from a document. When
a structure data object becomes a document, the document should keep a
discriminator that points to the shape ID of the source shape.

A client protocol should know the discriminator conventions of its format, such as
a `__type` member that holds `com.example#ShapeId`.

- A document should report its discriminator in a normalized form regardless of
  protocol, as `ShapeId`, through a method like `discriminator()`.
- A document that stores a discriminator should survive a change of protocol, even
  if the serialized representation of the discriminator differs between protocols.
- Some protocols serialize the shape ID of a document without its namespace. When
  the client connects to a service over such a protocol, it should configure the
  protocol to use the service namespace as the default namespace for documents.
  Serialization should always write an absolute shape ID, so that documents are
  free of context for downstream readers, for example when one service passes a
  document to another.

## Type registries

A type registry is a map from `ShapeId` to a way of building the data object for
that shape. Languages differ in how they represent data objects. Some use classes,
others use untyped dictionaries, so the value stored in a registry differs too.
This page uses the placeholder `RegistryEntry` for it. With the builder pattern
it can look like this.

```java
class RegistryEntry<T> {
    Class<T> type;

    // Manufactures a builder for the data object class that the document's data is
    // deserialized into. The builder has a reference to the schema for T.
    Supplier<ShapeBuilder<T>> supplier;
}
```

Whatever shape it takes, a `RegistryEntry` should include a way to find the
`Schema` for the type, because the schema is what drives serialization and
deserialization. In some implementations the schema is the entire entry (see
{ref}`Registry value type <client-guidance-type-registries-value-type>`).

In this page, to *register* an entry means to add it to the registry.

### Capabilities

A type registry should:

- Register an entry for a `ShapeId`. Dynamic registration is not required, and
  registration may happen while the registry is created.
- Look up an entry by `ShapeId`, so that the discriminator of a document finds its
  entry.
- Convert a document that has a discriminator into the data object of its shape,
  if the registry has an entry for that discriminator.
- Compose with other type registries.

### The package-level registry

A client package or a types-only package that is meant to be imported should
export a **primary type registry**, or a factory for it. Consumers should be able
to reach it statically, without creating a client first and without other
prerequisites or required arguments. A static method on the client class works,
as does a standalone class.

```java
// Static access from the client is preferred.
TypeRegistry registry1 = EventBridge.registry();

// A standalone class also works.
TypeRegistry registry2 = new EventBridgeRegistry();
```

Generate the registrations. The primary registry should include the structure
shapes of the service. It should not include unions. Modeled union values have
sometimes been sent with a discriminator such as an extra `__type` member, but
that is a quirk and not intended behavior.

A client can also create registries for other purposes. One useful registry is the
**error registry**, described next.

### The error registry

An error registry holds the structures that have the
[`error` trait](https://smithy.io/2.0/spec/type-refinement-traits.html#error-trait).
It lets a client protocol find the schema for an error response from the error's
discriminator, for example the `__type` of the payload, without a generated
mapping from error identifier to error type. The registry can be internal to the
package.

A client can omit the error registry if its existing error deserialization is not
compatible with a type registry. If the client has one, it should use it when it
deserializes errors in each client protocol, and it should include every structure
with the `error` trait. Pass it to the operation context so that the protocol can
use it.

### Interface

```java
public interface TypeRegistry {
    static TypeRegistry compose(TypeRegistry first, TypeRegistry second);

    // The class registered for the shape ID, or null.
    Class<? extends SerializableStruct> shapeClass(ShapeId shapeId);

    // Creates a builder for the shape, or null if the shape is not registered.
    ShapeBuilder<?> createBuilder(ShapeId shapeId);
    <T> ShapeBuilder<T> createBuilder(ShapeId shapeId, Class<T> type);

    // Deserializes a document into a shape from this registry.
    //   Throws if the document has no discriminator.
    //   Throws if the document does not match a registered shape.
    default <T> T deserialize(Document document) {
        ShapeId shapeId = document.discriminator();
        ShapeBuilder<T> builder = createBuilder(shapeId, shapeClass(shapeId));
        if (builder == null) {
            throw new UnsupportedOperationException(
                "Cannot find a registered shape to deserialize document: " + shapeId);
        }
        return document.asShape(builder);
    }

    // Optional. Generated code can instead register all entries while it
    // creates the registry.
    void register(ShapeId shapeId, RegistryEntry entry);

    // Optional. A ShapeId and a RegistryEntry form a map entry, so a registry
    // can offer iteration.
    Iterator<Map.Entry<ShapeId, RegistryEntry>> iterator();
}
```

```java
TypeRegistry typeRegistry;
Document document;

MyDataStructure myDataStructure = typeRegistry.deserialize(document);
```

The caller of `deserialize` should not be able to choose the protocol. A document
already carries the protocol context it needs. Letting a caller pick a protocol at
this point risks choosing the wrong one, and it would require tracking information
outside the document.

(client-guidance-type-registries-value-type)=
### Registry value type

The signature `asShape(ShapeBuilder<T>)` and the `RegistryEntry` that holds
builders suit languages with builders and runtime types. The input type of
`asShape` and the registry value type are linked, so changing one changes the
other. Choose the registry value type from the characteristics of the language.

| Objects have compile-time types | Objects have runtime types | Construction |
|---|---|---|
| Yes | Yes | Setters, constructors, or builders |
| No | Output types do, input types optionally | Literals or structs |
| Yes | No | Literals |

**Use the schema as the registry value type.** If the language does not use
builders, and a schema is enough to create the data object, a discriminator should
look up a `Schema`, and the document should convert using it.

```java
interface Document {
    <T> T asShape(Schema schema);
}

interface TypeRegistry {
    Schema schema(ShapeId shapeId);

    default <T> T deserialize(Document document) {
        ShapeId shapeId = document.discriminator();
        Schema schema = schema(shapeId);
        if (schema == null) {
            throw new UnsupportedOperationException(
                "Cannot find a registered shape to deserialize document: " + shapeId);
        }
        return document.asShape(schema);
    }
}
```

**Use a tuple.** If a schema alone does not suffice to create the object, the
entry can hold more, such as the runtime type or a factory function.

```java
class RegistryEntry<T> {
    Schema schema;
    Class<T> type;
    Function<?, ?> factory;
}

interface Document {
    <T> T asShape(RegistryEntry<T> entry);
}

interface TypeRegistry {
    RegistryEntry<?> entry(ShapeId shapeId);
}
```

**Pass in a mutable instance.** If data objects are typed and mutable, the
registry can create an empty instance and the document sets its fields.

```java
interface TypeRegistry {
    Schema schema(ShapeId id);
    <T> T newInstance(ShapeId id);
}

interface Document {
    <T> T asShape(T instance, Schema schema);
}
```

**Use the schema when objects have no runtime types.** A language that handles
data objects as dictionaries or maps should use the schema as the registry value
type. Without runtime type differentiation, schemas can still drive the creation
of data objects from documents or from serialized data.

```typescript
// Data objects are untyped at runtime.
const documentData = {
  __type: "com.animals#Bird",
  name: "Iago",
  colors: ["red", "blue"],
};

// A wrapper that tracks the serde settings of the document.
const document = new JsonDocument(documentData, settings);

class TypeRegistry {
  getSchema(shapeId: string): SchemaRef { /* ... */ }

  deserialize<T>(document: Document): T {
    const schema = this.getSchema(document.getDiscriminator());
    return this.createDeserializer(document.settings).read(schema, document.data);
  }
}

const bird: Bird = typeRegistry.deserialize(document);
```

### Initialization

Creating a type registry should not slow application start. A package with many
shapes can have a large registry. The way to avoid that cost depends on the
language, but the interface that consumers use to reach the registry should stay
the same however the generator builds it. A generator can use an eager builder for
small registries and a lazy builder for large ones.

```java
class ExampleStaticTypeRegistryContainer {
    // Eager loading. Use for small registries.
    static final TypeRegistry TYPE_REGISTRY = TypeRegistry.builder()
        .putType("shapeId1", Type1.class, Type1::builder)
        .putType("shapeId2", Type2.class, Type2::builder)
        .build();

    // Lazy loading. Use for large registries.
    static final TypeRegistry LAZY_TYPE_REGISTRY = TypeRegistry.builder()
        .putType("smithy.example#Person", () -> Person.class, () -> Person::builder)
        .build();
}
```

```javascript
// An asynchronous factory defers the initialization work away from package load.
import { createTypeRegistry } from "@org/service";

const typeRegistry = await createTypeRegistry();
```

A registry's lifecycle can follow the lifecycle of the client when the client uses
it to route errors. Let callers create and release type registries.

## Handling errors with a type registry

A client can use a type registry to deserialize an error response, including
errors that the model does not list on the operation or does not define at all.
This applies when a service sends errors that originate in an intermediate layer
such as authentication, a load balancer, or a throttling layer. Register these
errors, together with the modeled errors of the service, in the error registry.

Given an error response, a protocol can proceed as follows:

1. Check whether the body is in the payload format that the protocol uses. If it
   is, look for a discriminator in the known body and header locations, for
   example a `__type` member in the payload. If it is not, look for a discriminator
   in a known header location. Consider using the body in the unexpected format as
   the message of the error.
2. If no discriminator is found, raise a generic error that follows the existing
   conventions of the client.
3. If the discriminator names an error modeled on the operation, deserialize that
   error. If it names an error that exists in the registry but is not modeled on
   the operation, the registry can deserialize it, so callers get more specific
   information than they would otherwise. Selecting an unmodeled error from the
   discriminator can change behavior that callers already depend on, depending on
   what the client did before.
4. Deserialize the response into a discriminated document with the protocol's
   shape deserializer and the prelude document schema.
5. Convert the document to the data object with the registry's `deserialize`
   method, and raise the result to the caller if deserialization succeeds.

## Interoperating with other type systems

Defining open content with JSON Schema is not recommended. Services that already
expose APIs built on JSON Schema, or on types that an object mapper generates, can
still send such values through a document. A caller can:

1. Use an object mapper to convert the value into basic types: list, map, string,
   number, boolean, byte array, and timestamp.
2. Create a document from those basic types with a method such as
   `Document.createFromObject`.

To read a value, convert the document to basic types with a method such as
`document.toObject()` and then use the object mapper to build the target type.

Object mappers that infer serialization from code are less reliable than schemas
across languages and protocol changes. The inferred names depend on the language
(a lowercase method name might become a lowercase JSON field in one language and
an uppercase one in another), and a mapper that targets JSON cannot represent the
blobs and timestamps that other formats support.

## Testing

Test documents and conversions with a model that has blob, timestamp, and
differently formatted timestamp members, and with JSON codec settings that cover
`jsonName`, `timestampFormat` use, and the default namespace and timestamp format.
For each test subject, create four representations of one value and compare them:

1. A canonical serialization: the serialized test data, converted to a document
   and written with the JSON codec's serializer using the prelude document schema.
   No shape type is involved.
2. A document created from that serialization, by parsing the JSON text.
3. A canonical data object: the canonical serialization deserialized with the
   subject's schema.
4. A document created from the canonical data object, with `Document.of`.

Then check these six properties:

1. The canonical data object is the one created from the canonical serialization.
   (This is the setup.)
2. Converting the document from the data object back with `asShape` gives the
   canonical data object.
3. Converting the document from the serialization with `asShape` gives the
   canonical data object.
4. Serializing the canonical data object gives the canonical serialization.
5. Serializing the document from the serialization with `writeDocument` gives the
   canonical serialization.
6. Serializing the document from the data object gives the canonical
   serialization.

When a test case is expressed in JSON, treat a base64 string as a blob, treat a
string in `date-time` form as a timestamp, and give numbers the first type in the
ambiguous-number list that holds them.

Also add these scenarios:

- For each protocol test of a protocol that supports documents, verify that the
  input and output data objects convert to and from documents without loss of
  information (a round trip).
- For a map document created from serialized data, verify that iterating its
  entries yields the entries in the order in which they appeared in the source
  data.

## Test cases

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an `id` and a `documentation` sentence.

* [new-document-type-test-cases.json](https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/guides/client-guidance/tests/new-document-type-test-cases.json) and its [schema](https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/guides/client-guidance/tests/new-document-type-test-cases.schema.json): Serialization cases for document types and type registries. 6 tests.
