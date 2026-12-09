(client-guidance-schemas)=
# Schemas and Serialization

A **schema** is a runtime description of a Smithy shape. It records the shape
ID, the shape type, the members of aggregate shapes, and the subset of traits
that affect serialization. Serializers and deserializers read schemas to decide
how to encode and decode a value, so generated code does not need to contain a
serializer for every combination of shape and protocol.

Clients that generate model-ignorant serialization code emit one serializer and
one deserializer per shape per protocol. The generated size grows with
`shapes * protocols`, the set of shapes the client can serialize is fixed at
generation time, and the protocol cannot change without regenerating the client.
A schema-based client generates one schema per shape and implements each
serialization format once, as a library. The generated size does not depend on
the number of protocols, and the same shape can be written to any format that has
a serializer.

The Java-like interfaces in this section are illustrative behavioral contracts,
not mandatory source-compatible APIs. Implementations may adapt names, types,
synchronous or asynchronous execution, mutability, and lifecycle management to
the idioms of their language while preserving the behavior described here. The
same applies to the examples' use of builders and getters: any data object
creation mechanism (constructor, factory, struct literal) and any property access
mechanism can stand in for them, and a `ShapeId` can be replaced by its string
form, `namespace#Name`.

A client that implements this guide should meet these goals:

- **Open-world serialization.** A shape from any Smithy model can be serialized
  to any available format without regenerating code, and customers can add
  formats the client does not know about.
- **Runtime protocol selection.** A generated client sets a default protocol, and
  a customer can replace it with another protocol at runtime without
  regenerating the client.
- **Serialization outside operations.** A customer can use the types exported by
  a client package with a codec to serialize a shape to a file, a queue message,
  or an untyped storage API.
- **Speed and flexibility together.** Serialization and deserialization should
  not require a document object model or reflection.

[Document types and type registries](type-registries.md) builds on this guide.
The two should be implemented together.

## Components

The serialization architecture has these components.

- **Schema.** Runtime data describing one shape and its serialization-relevant
  traits.
- **Shape serializer.** Writes values of the Smithy data model to a serial
  format. Implementations are format-specific and shape-agnostic.
- **Shape deserializer.** Reads values of the Smithy data model from a serial
  format.
- **Codec.** A pairing of a shape serializer and a shape deserializer for one
  byte-oriented format, such as JSON, XML, or CBOR.
- **Client protocol.** Builds a protocol-specific request from an operation input
  and builds an operation output or error from a protocol-specific response,
  using one or more codecs.
- **Client transport.** Sends a request and receives a response.

Generated shape code needs only a schema, and code that feeds the shape's values
to a serializer (or reads them from a deserializer). Everything else is library
code.

## Schemas

A schema is a subset of a shape and its traits. Member schemas point to the
schemas of their targets, so the schema graph mirrors the shape graph, including
recursive structures.

A schema should:

- Store the shape's full shape ID.
- Identify its shape type. At minimum this is the enumeration of simple and
  aggregate types. Service and operation types are useful for clients that
  describe operations with schemas.
- Provide access to its traits and trait data.
- Contain only traits that matter for serialization (see
  {ref}`Trait inclusion <client-guidance-schemas-trait-inclusion>`).
- Not refer to the generated type or data object that represents the shape.

Schemas are data about shapes. They should not create instances of the target
type. If a schema carried a constructor for its type, replacing how values are
created (for example, to validate a shape while deserializing it) would mean
rebuilding the entire schema graph. Creating the typed value is the
responsibility of the deserializer's caller, typically generated code, which
keeps schemas independent of generated types.

If the client generates its data object types, it should generate the schemas as
well, and every generated data object type should have a schema. Code
generators should produce schemas from the shapes in the model and account for
traits applied to both the shape and its members.

```java
public interface Schema {
    ShapeId id();

    // The Smithy shape type, such as STRING, LIST, STRUCTURE, or OPERATION.
    ShapeType type();

    // Whether this schema is a member schema.
    boolean isMember();

    // Traits on this schema. Implementations may return a map keyed by
    // shape ID, and may add lookups such as hasTrait(ShapeId) or
    // getTrait(Class).
    Collection<Trait> traits();

    // The member name, or null if this is not a member schema.
    String memberName();

    // The member schema of a structure or union, or null if absent.
    Schema member(String memberName);

    // Collection schemas.
    Schema listMember();
    Schema mapKey();
    Schema mapValue();

    // Iteration over the members of a structure or union. The signature
    // should follow the iteration idioms of the language.
    Iterator<Schema> members();

    // Optional: positional lookup for generated code. See "Member position
    // indexing".
    Schema member(int position);
    int memberIndex();
}
```

A shape instance may expose its schema at runtime, for example as a static
property of its class. In languages with a distinct class per shape, this is the
preferred way to tie a data object to its schema.

```java
public final class Bird {
    public static final Schema SCHEMA = Schema.structureBuilder(ShapeId.from("com.animals#Bird"))
        .putMember("name", PreludeSchemas.STRING)
        .putMember("colors", Schema.listBuilder(ShapeId.from("com.animals#ColorList"))
            .putMember("member", PreludeSchemas.STRING)
            .build())
        .build();

    private String name;
    private List<String> colors;
}
```

### Which shapes have schemas

Every exported type should have an exported schema, and a schema should not be
exported for a type that is not exported. Shapes that do not generate a distinct
type still have a schema, because their member schemas are reachable from the
schema of the shape that contains them.

```smithy
structure MyContainer {
    myList: MyList
}

list MyList {
    member: String
}
```

If a client generates `MyContainer` as a class and `MyList` as a plain list
property of that class, only `MyContainer` has an exported schema. The list
schema is reachable only as the target of the `myList` member schema.

Operation, service, and other non-data shapes may have schemas. They are not
needed for serialization of data shapes, but an operation schema (input schema,
output schema, and operation-level serialization traits) can replace an existing
operation descriptor and moves more client behavior out of code generation and
into library code.

### Member schemas

A member schema describes a member shape. It should provide a way to tell that it
is a member (for example `isMember()`, or `type() == MEMBER`) and a reference to
the target shape's schema.

Implementations may combine the member and its target into a single schema
object. A combined schema reports the type of its target, answers `isMember()`
with true, and exposes both the traits declared on the member and the traits of
the target.

```java
Schema struct;
Schema stringMember = struct.member("name");

// The combined schema identifies as a member and as the target type.
boolean isMember = stringMember.isMember();
boolean isString = stringMember.type() == ShapeType.STRING;
```

When member and target are combined, member-level traits override target-level
traits of the same type. Serializers usually need the effective trait (the
member's trait if present, else the target's). Some serializers also need to know
whether a trait was declared on the member itself. A combined schema should offer
both views.

### Collection schemas

List and map schemas should return the schema of their member and value. Set
shapes are deprecated, and should be treated as lists.

A map schema should also provide a key schema. The key can carry traits, for
example `xmlName`.

### Structure and union schemas

Structure and union schemas should support iterating their members, where each
member has a name and a member schema. Lookup by member name is the stable way to
find a member.

### Member position indexing

Schemas may also support positional lookup of members, which lets generated
deserialization code use an integer `switch` instead of string comparisons. Member
positions are not stable across model revisions, so the positional API should be
unavailable to application code where the language allows it, and discouraged
where it does not. Only generated code, which is regenerated with the model,
should depend on positions.

(client-guidance-schemas-trait-inclusion)=
## Trait inclusion

A schema carries a subset of the traits of its shape. Traits that play no role in
serialization or other runtime behavior add code size and memory use for no
benefit.

Use two groups to choose the traits:

1. **Initial set.** Include traits that are in the `traits` list of any
   [`authDefinition`](https://smithy.io/2.0/spec/authentication-traits.html#authdefinition-trait)
   or
   [`protocolDefinition`](https://smithy.io/2.0/spec/protocol-traits.html#protocoldefinition-trait)
   trait definition. Include
   [constraint traits](https://smithy.io/2.0/spec/constraint-traits.html) only if
   the client validates those constraints.
2. **Inclusion list.** A configurable list augments the initial set with traits
   that a particular client needs. For example, `sensitive` is not in the initial
   set, but a default logging filter built on schemas needs it.

The code generator should let integrations extend the inclusion list through its
API, and should also allow it through code generator configuration. An
integration should not be able to remove traits that the generator itself added
for its own functionality, but it should be able to remove traits that it added.

A change to trait inclusion that affects behavior should not break existing
users. Treat backward compatibility as more important than the recommendations
below.

### Recommended inclusions

The following table lists recommendations. It assumes that operations are
generated, that the input and output structures and their closure have schemas,
and that operation shapes may not. Clients that generate operation schemas or
support dynamic behavior need a larger set. Traits marked "conditional" should be
included only when the stated condition holds.

| Trait | Include | Condition |
|---|---|---|
| `smithy.api#length`, `pattern`, `range`, `uniqueItems` | Conditional | The client validates the constraint. |
| `smithy.api#enum` (deprecated) | Conditional | The client validates the constraint. |
| `smithy.api#default` | Conditional | The client populates default values. |
| `smithy.api#required`, `sparse` | Conditional | The client enforces the trait. |
| `smithy.api#sensitive` | Yes | Logging redaction and similar uses. |
| `smithy.api#idempotencyToken` | Conditional | The client generates tokens automatically. |
| `jsonName`, `mediaType`, `timestampFormat` | Yes | |
| `xmlAttribute`, `xmlFlattened`, `xmlName`, `xmlNamespace` | Yes | |
| `eventHeader`, `eventPayload`, `streaming` | Yes | |
| `requiresLength` | Conditional | The client enforces the trait. |
| `http`, `endpoint` | Conditional | The client uses operation schemas. |
| `httpError` | Optional | |
| `httpHeader`, `httpLabel`, `httpPayload`, `httpPrefixHeaders`, `httpQuery`, `httpQueryParams`, `httpResponseCode` | Yes | |
| `hostLabel` | Yes | |
| `smithy.rules#contextParam` | Yes | |
| `aws.api#arn` | Conditional | The client builds ARNs automatically. |
| `smithy.mqtt#topicLabel` | Conditional | The client supports MQTT bindings. |
| `aws.protocols#awsQueryError` | Yes | Needed to find an error schema from an `awsQuery` error code. |

### Recommended exclusions

Most traits have no effect in a client at runtime and should not be included.
The following groups should be excluded.

- **Documentation and annotation traits**, such as `documentation`, `examples`,
  `externalDocumentation`, `since`, `tags`, `title`, `unstable`, `internal`, and
  `recommended`. The `deprecated` and `recommended` traits belong in generated
  documentation or language-level annotations, not in schemas.
- **Model-shape refinement traits**, such as `input`, `output`, `error`, `mixin`,
  `enumValue`, `idRef`, and `private`. Mixins and `internal` should be removed
  by preprocessing the model. `clientOptional` should also be preprocessed, and
  `addedDefault` should be included only if existing behavior depends on it.
- **Behavior traits**, such as `idempotent`, `readonly`, `retryable`,
  `paginated`, and `requestCompression`. If a client needs `retryable`, generate
  it into the type instead.
- **Resource traits**, such as `property`, `notProperty`, `references`, and
  `resourceIdentifier`.
- **Authentication traits**, such as `httpBasicAuth`, `httpBearerAuth`,
  `httpApiKeyAuth`, `auth`, `optionalAuth`, `aws.auth#sigv4`, and
  `aws.auth#sigv4a`.
- **Protocol definition traits**, such as `aws.protocols#restJson1`,
  `aws.protocols#awsJson1_0`, and `smithy.protocols#rpcv2Cbor`.
- **Endpoint configuration traits**, such as `smithy.rules#endpointRuleSet`,
  `clientContextParams`, `staticContextParams`, and `operationContextParams`.
  Operations that use endpoint discovery should still handle it, but the
  discovery traits do not need to be in the schema.
- **Test, tooling, and service-descriptive traits**, such as `smithy.test#*`,
  `smithy.waiters#waitable`, `aws.api#service`, `aws.iam#*`,
  `aws.cloudformation#*`, `aws.apigateway#*`, and `aws.endpoints#*`.
- **`aws.api#data`** is discouraged, because `sensitive` covers redaction.

### Traits as runtime objects

Model-ignorant generators only see traits at generation time. A schema-based
client reads traits during serialization, so it needs a runtime representation.
For example, an XML serializer reads `xmlName` from the schema because the data
object only knows member names.

A statically typed language can recreate the Smithy trait class hierarchy for
runtime use (or reuse it, on a platform that can load the Smithy libraries). Any
runtime representation works as long as it carries the equivalent trait
information.

Schemas should look up traits dynamically, for example in a map keyed by shape ID
or by an index allocated for each trait type. Do not hard-code getters for known
traits on the schema. A new serialization engine can then read traits that the
schema type was not written for, and adding a trait to a model does not change
the public interface of the schema.

### Unknown traits

Customers can define their own traits, so the handling of traits that the code
generator does not recognize should be configurable.

By default, the generator should write an unrecognized trait into the schema as
is: the trait is keyed by its shape ID and its value is represented as a
document. Where a generator renders trait values as something other than a direct
copy of the model value, it should accept a function that controls how a given
trait is rendered.

```java
public interface TraitRenderer {
    String render(Trait trait);
}

public final class SchemaTraitExtension {
    private final Map<ShapeId, TraitRenderer> customization = new HashMap<>();

    public void add(ShapeId traitShapeId, TraitRenderer traitRenderer) {
        customization.put(traitShapeId, traitRenderer);
    }
}
```

For example, a generator integration for the `aws.protocols#awsQueryError` trait
could render the trait as a tuple of `(code, httpResponseCode)` instead of a
dictionary or document. The integration that defines a trait is the one that
knows how a runtime should consume it, so the extension point keeps trait-specific
representations out of the core generator.

## Shape serialization

A shape serializer writes values of the Smithy data model to a serialization
target. The target type depends on the implementation. A serializer that writes
an HTTP header value might produce a string, and a serializer for a request body
might produce a byte array or byte stream.

Every write method receives a schema and a value. The serializer reads the schema
to decide how to encode the value.

A serializer should support every simple and aggregate Smithy type:

- `boolean`, `byte`, `short`, `integer`, `long`, `float`, `double`,
  `bigInteger`, `bigDecimal`
- `string`, `enum`, `intEnum`
- `blob` and `timestamp`
- `document`, and null (for sparse collections)
- `list`, `map`, `structure`, `union`

The serializer should be able to finalize the buffered output, for example with a
`flush` method that returns the serialized representation. Where the serializer
holds resources or pooled objects, the language's resource cleanup construct
(`AutoCloseable`, a context manager, a destructor) can release them.

Languages with static types should provide one write method per type. Dynamically
typed languages can implement a single `write(schema, value)` method, or a subset
of the typed methods, as long as every possible input type can be written. Data
objects should be able to describe themselves to the serializer without
reflection. If the language has no base type for such objects, the serializer
should accept any object that conforms to its paired schema.

```java
public interface ShapeSerializer<F> {
    // Returns the serialized form of the data written so far.
    F flush();

    void writeStruct(Schema schema, SerializableStruct struct);
    <K, V> void writeMap(Schema schema, Map<K, V> map);
    <V> void writeList(Schema schema, List<V> list);
    void writeBoolean(Schema schema, boolean value);
    void writeByte(Schema schema, byte value);
    void writeShort(Schema schema, short value);
    void writeInt(Schema schema, int value);
    void writeLong(Schema schema, long value);
    void writeFloat(Schema schema, float value);
    void writeDouble(Schema schema, double value);
    void writeBigInteger(Schema schema, BigInteger value);
    void writeBigDecimal(Schema schema, BigDecimal value);
    void writeString(Schema schema, String value);
    void writeBlob(Schema schema, byte[] value);
    void writeTimestamp(Schema schema, Instant value);
    void writeDocument(Schema schema, Document value);

    // Null is not a Smithy type, but sparse lists and maps need it.
    void writeNull(Schema schema);

    // Optional helpers for streaming blobs and event streams.
    void writeDataStream(Schema schema, DataStream value);
    void writeEventStream(Schema schema, Publisher<? extends SerializableStruct> value);
}
```

The type parameter `F` is the serialization target. It appears here to show where
the output goes, and implementations may omit it.

A serializer reads serialization traits from the schema because it knows which
traits it supports and the shape does not. Passing serialization traits as method
arguments (for example `writeTimestamp(format, value)`) does not scale. The set
of serialization traits is open, a shape does not know whether a given
serializer uses a given trait (a flattened list means nothing to a JSON
serializer), and every new trait would change the signatures of an interface that
third parties implement.

## Shape deserialization

A shape deserializer reads values from a serialization source and produces the
values that generated code assembles into data objects. The source type depends
on the implementation: a string for an HTTP header, a byte array or stream for a
CBOR body. The schema tells the deserializer how to read from the source.

A deserializer that adapts an existing parsing library is fine. The interface
does not require a hand-written parser.

```java
public interface ShapeDeserializer<F> {
    boolean readBoolean(Schema schema);
    byte[] readBlob(Schema schema);
    byte readByte(Schema schema);
    short readShort(Schema schema);
    int readInteger(Schema schema);
    long readLong(Schema schema);
    float readFloat(Schema schema);
    double readDouble(Schema schema);
    BigInteger readBigInteger(Schema schema);
    BigDecimal readBigDecimal(Schema schema);
    String readString(Schema schema);
    Instant readTimestamp(Schema schema);
    Document readDocument();

    // Used to parse sparse lists and maps.
    boolean isNull();
    default <T> T readNull() {
        return null;
    }

    // Number of elements if the source knows it, otherwise -1. Callers can use
    // it to size collections.
    int containerSize();

    <T> void readStruct(Schema schema, T state, StructMemberConsumer<T> consumer);
    <T> void readList(Schema schema, T state, ListMemberConsumer<T> consumer);
    <V> void readMap(Schema schema, V state, MapMemberConsumer<String, V> consumer);
}
```

Deserializers can push members to the caller (as above) or the caller can pull
members from the deserializer. Pushing is preferred. A pull API that returns an
optional value for each requested member needs boxing for primitives, and it
forces the deserializer to return members in an order that can differ from the
source order, which in turn needs an intermediate document object model for every
format.

Where the builder pattern is idiomatic, a builder should be able to populate
itself from a deserializer. This allows one shape to be assembled from several
sources, such as HTTP bindings and a payload.

```java
public interface ShapeBuilder<Shape> {
    Shape build();
    ShapeBuilder<Shape> deserialize(ShapeDeserializer decoder);
}
```

### Typed languages and the consumer pattern

A deserializer that has only a schema and wants to produce a typed data object
would look up each member by name and set it through reflection or a map. Typed,
compiled languages should avoid that by letting the generated builder supply a
consumer. The consumer is called once per member, receives the builder as state,
and switches on the member index.

```java
public final class Bird {
    public static final Schema SCHEMA;

    public static class Builder {
        public Builder deserialize(ShapeDeserializer deser) {
            deser.readStruct(
                SCHEMA,
                this,
                (Builder builder, Schema member, ShapeDeserializer de) -> {
                    switch (member.memberIndex()) {
                        case 0 -> builder.name(de.readString(SCHEMA.member(0)));
                        case 1 -> {
                            List<String> colors = new ArrayList<>();
                            de.readList(
                                SCHEMA.member(1),
                                colors,
                                (List<String> state, ShapeDeserializer d) ->
                                    state.add(d.readString(PreludeSchemas.STRING)));
                            builder.colors(colors);
                        }
                        default -> throw new UnsupportedOperationException(member.toString());
                    }
                });
            return this;
        }
    }
}
```

Pass state through the consumer's parameters instead of capturing variables from
the enclosing scope. Capturing closures often allocate on each call and prevent
inlining and escape analysis.

## Codecs

A **codec** pairs a shape serializer with a shape deserializer for a byte-oriented
format. A format that can save a data object to disk is a candidate for a codec.
JSON, XML, and CBOR are codecs. Text formats count because the text is
transferred as bytes.

A codec is not a protocol and not a format. Several protocols can share a codec
and still differ in behavior: `restJson1` and `awsJson1_0` both use a JSON codec,
but they differ in timestamp defaults and in whether `jsonName` applies. Those
differences are codec settings, which belong in a settings object passed to the
codec rather than in the codec interface (see
{ref}`Codec settings by protocol <client-guidance-schemas-codec-settings>`).

A codec should:

- Create a shape serializer and a shape deserializer.
- Work with bytes of payload only. A codec does not build HTTP messages, MQTT
  messages, or other protocol framing. The protocol decides where the payload goes.
- Be publicly documented, so that third parties can add custom codecs.

Codecs may offer convenience methods, such as serializing a data object to bytes
or deserializing a data object from bytes.

A client should provide codecs for each format it supports symmetrically,
including JSON, XML, and CBOR. A format that has only one direction, such as the
`awsQuery` request format, may offer a codec whose deserializer creation method
returns nothing.

```java
public interface Codec<F> {
    ShapeSerializer<F> createSerializer();

    ShapeDeserializer<F> createDeserializer();
}
```

Customers can use a codec directly to serialize a typed shape outside of an
operation.

```java
Bird bird = Bird.builder().name("Iago").build();

Codec json = JsonCodec.builder().build();
String text = json.serializeToString(bird);     // {"Name":"Iago"}

Codec xml = XmlCodec.builder().build();
String markup = xml.serializeToString(bird);    // <Bird><Name>Iago</Name></Bird>
```

## Client protocols

A **client protocol** uses codecs, shape serializers, and shape deserializers to
serialize requests and deserialize responses. Client protocols should reuse the
shared serialization code instead of duplicating it. The name distinguishes it
from a server-side protocol that would do the reverse.

A client should implement a client protocol for each protocol it supports, such as
[`aws.protocols#awsJson1_0`](https://smithy.io/2.0/aws/protocols/aws-json-1_0-protocol.html),
[`aws.protocols#awsJson1_1`](https://smithy.io/2.0/aws/protocols/aws-json-1_1-protocol.html),
[`aws.protocols#restJson1`](https://smithy.io/2.0/aws/protocols/aws-restjson1-protocol.html),
[`aws.protocols#restXml`](https://smithy.io/2.0/aws/protocols/aws-restxml-protocol.html),
[`aws.protocols#awsQuery`](https://smithy.io/2.0/aws/protocols/aws-query-protocol.html),
[`aws.protocols#ec2Query`](https://smithy.io/2.0/aws/protocols/aws-ec2-query-protocol.html),
and
[`smithy.protocols#rpcv2Cbor`](https://smithy.io/2.0/additional-specs/protocols/smithy-rpc-v2.html).

The interface should:

- Not be specific to HTTP. Smithy is protocol-agnostic, and the same interface
  can describe protocols over MQTT, Unix domain sockets, or in-memory calls.
- Provide the shape ID of the protocol. This lets code and tools find protocols
  at generation time or runtime.
- Describe the request and response message types that the protocol uses (for
  example, HTTP request and response). A client should compare them with the
  types of the transport at build time or runtime.
- Serialize a request for a specific call and endpoint. A call carries what the
  protocol needs to build a request: the operation schema, the input, the
  [context](context.md), and any per-call configuration.
- Deserialize the response to such a request, using the same operation and
  context.
- Update an already serialized request with a new endpoint. Interceptors can
  change the endpoint after serialization, so the protocol should not be the only
  place that can construct a request with a given endpoint.
- Expose its payload codec. It may return nothing if the protocol has no payload
  codec or uses several. Asymmetric protocols such as `awsQuery` and `ec2Query`
  return nothing for their payload codec, whether or not they use codecs
  internally.
- Be publicly documented, so that a third party can implement a protocol and use
  it with any generated client without changing the code generator.

### Operation descriptor

The protocol needs the schemas for the input and output of an operation, and the
operation-level traits that affect serialization. A client that already has an
operation descriptor can extend it with that information. A client that generates
operation schemas can pass the schema instead. The protocol only needs the
information to be available, whether it comes from an operation object, from the
call context, or from another mechanism.

```java
public interface Operation<Input, Output> {
    Schema inputSchema();
    Schema outputSchema();

    // May be a map. Includes traits such as http.
    Collection<Trait> operationTraits();

    // Used to create error values. See the type registry guidance.
    TypeRegistry typeRegistry();
}
```

An alternative is an operation schema that extends `Schema` with the input and
output schemas.

### Protocol interface

```java
public interface ClientProtocol<RequestT, ResponseT> {
    ShapeId shapeId();

    // The codec for the main payload, or null.
    Codec payloadCodec();

    Class<RequestT> requestType();
    Class<ResponseT> responseType();

    <Input, Output> RequestT serializeRequest(
        Operation<Input, Output> operation,
        Input input,
        Context context,
        URI endpoint
    );

    RequestT updateServiceEndpoint(RequestT request, Endpoint endpoint);

    <Input, Output> Output deserializeResponse(
        Operation<Input, Output> operation,
        Context context,
        ResponseT response
    );
}
```

The `serializeRequest` and `deserializeResponse` methods may take an operation
schema instead of an `Operation`. The deserialization path should have access to
the [type registry](type-registries.md) to deserialize errors, and the client can
make it available through the operation, through the context, or as an argument.

A generated client sets a default protocol and transport, and a customer can
replace either one.

```java
ServiceClient client = ServiceClient.builder()
    .protocol(new RestJsonClientProtocol())
    .transport(new HttpClientTransport())
    .build();
```

(client-guidance-schemas-codec-settings)=
### Codec settings by protocol

Protocols that share a codec still differ in how they serialize. A codec settings
object holds those differences, and each protocol supplies the settings it needs
to the codecs and serializers it uses. Traits such as `jsonName` and
`timestampFormat` are present in schemas, but a protocol applies them only when it
supports them. For example, `awsJson1_0` and `awsJson1_1` do not use `jsonName`,
while `restJson1` does.

| Protocol | Codec | Used for | Settings |
|---|---|---|---|
| `restJson1` | JSON | Payload | Use `jsonName`. Use `timestampFormat`, default `epoch-seconds`. |
| `restJson1` | String | Header, label, query | Use `timestampFormat`. Default `http-date` in headers and `date-time` in query and label. |
| `awsJson1_0`, `awsJson1_1` | JSON | Payload | Use `timestampFormat`, default `epoch-seconds`. Ignore HTTP bindings and `jsonName`. |
| `restXml` | XML | Payload | Use `timestampFormat`, default `date-time`. |
| `restXml` | String | Header, label, query | Use `timestampFormat`. Default `http-date` in headers and `date-time` in query and label. |
| `awsQuery`, `ec2Query` | Query | Serialization | Use `timestampFormat`, default `date-time`. Ignore HTTP bindings. |
| `awsQuery`, `ec2Query` | XML | Deserialization | Use `timestampFormat`, default `date-time`. Ignore HTTP bindings. |
| `rpcv2Cbor` | CBOR | Payload | Ignore `timestampFormat` and use `epoch-seconds` only. Ignore HTTP bindings. |

`awsQuery` and `ec2Query` do not need their own codec, because the request and
response formats differ.

### HTTP bindings

HTTP bindings place members in headers, the URI, the query string, the response
status code, or the payload. This behavior is not part of the codec interface. A
protocol that uses HTTP bindings combines a codec for the body with independent
serializers for the other parts of the message. `restJson1` and `restXml` have
different payload codecs and can share the serializer that writes headers, labels,
and query parameters. A string-based serializer and deserializer suffice for those
parts, and are also useful for logging and debugging.

```java
class HttpRequestSerializer<T> {
    private final Schema schema;                         // operation input schema
    private final T input;                               // operation input object
    private final Codec codec;                           // payload
    private final ShapeSerializer<String> stringSerializer;  // headers, labels, query

    public HttpRequest serialize() {
        // For each input member:
        //   header, query, or label binding: write with the string serializer.
        //   payload binding or no binding: write with the codec's serializer
        //   into the request body.
    }
}
```

Protocols with common structure can share base types. A natural arrangement has
a base class for HTTP-based protocols, one for RPC-style HTTP protocols that
`awsJson1_0`, `awsJson1_1`, `awsQuery`, `ec2Query`, and `rpcv2Cbor` extend, and
one for HTTP-binding protocols that `restJson1` and `restXml` extend. Protocols
that share a wire format (the two `awsJson` versions) can also share an
implementation.

## Client transports

A client transport is an extension point for sending a request and receiving a
response. It is an open-ended piece of the architecture. A client does not need
one for schema-based serialization, and may omit it if it conflicts with the
client's existing public API.

A transport should:

- Send a request and return a response.
- Hide the details of the networking layer, for example by mapping failures to a
  documented set of errors such as `ConnectTimeout`, `ConnectionAcquireTimeout`,
  `TlsNegotiationTimeout`, `TlsNegotiationError`, `ConnectionClosed`,
  `TimeToFirstByteTimeout`, and `ProtocolNegotiationError`.
- Report the request and response types it supports, so the client can check
  them against the protocol's types.
- Be publicly documented for extension.

```java
public interface ClientTransport<RequestT, ResponseT> {
    Class<RequestT> requestType();
    Class<ResponseT> responseType();

    // Asynchronous where the language has an idiomatic construct for it.
    CompletableFuture<ResponseT> send(Context context, RequestT request);
}
```

## Lifecycle

Codecs and client protocols hold no per-call state. They should be immutable and
thread-safe, so they can live as long as the client that holds them.

Shape serializers and deserializers receive data to work on, so their lifecycle is
the serialization of a single object. A serializer that creates other serializers
(for example, a top-level serializer that delegates header writes to a string
serializer) follows the same lifecycle. An implementation that reuses instances
needs to reset them between inputs.

## Implementation order

Implement schemas and serialization in an order that keeps the existing client
working:

1. Implement the schema type.
2. Generate schemas for a test model or a public service model, next to the
   existing generated code. This lets you verify that schemas hold the expected
   traits without breaking the client.
3. Choose one HTTP protocol. `rpcv2Cbor` has no HTTP bindings. `restXml` includes
   them and is harder.
   1. Implement the shape serializer and deserializer for the protocol's format.
   2. Group them into a codec.
   3. Implement a string-based serializer and deserializer for headers and
      similar parts.
   4. Implement the client protocol, using the codec for the body and the string
      serializers for the rest of the message.
   5. Run the existing end-to-end tests and the protocol tests for that protocol.
4. Switch a test client's generation to the new implementation.
5. Remove the generated components that nothing uses.
6. Implement the remaining protocols, codecs, and serializers.
7. Generate sample clients that use other protocols.
8. Generate the remaining clients.
9. Implement [document types and type registries](type-registries.md).

After the client uses schemas and the runtime protocols, changing the default
protocol of a generated client should change nothing in the generated code except
the default protocol entry in the client configuration. That is a useful check.

## Pitfalls

- Do not generate a serializer and deserializer per protocol per shape. It can be
  slightly faster but it closes the world of types and increases artifact size.
- Do not generate serializers and deserializers specifically for shapes that are
  sent through document types. The artifact grows by the same factor.
- Do not assume that serializing a shape into a document is protocol-independent.
  A structure inside a document still follows the protocol-specific traits of the
  surrounding protocol, such as `jsonName`.
- Do not put protocol-specific functionality on generated types. Adding a new
  protocol should not change the signatures of previously generated code.
- Do not apply serialization traits for protocols that do not support them. A
  schema may carry `jsonName` or `timestampFormat`, but a protocol that ignores
  those traits must not use them when it serializes or deserializes.

## Testing

Keep all existing end-to-end and integration tests that exercise public
interfaces. Write a unit or integration test for each behavior this guide
requests. The
[protocol compliance tests](https://smithy.io/2.0/additional-specs/http-protocol-compliance-tests.html)
test this architecture best. Add the ones that your client does not run and has no
backward compatibility reason to skip.

Add these scenarios:

- Using one version of the client and one client class, make separate requests
  with two different protocols against a service that supports both.
- Serialize and deserialize recursive shapes, which produce recursive schemas.
  Several protocol test suites already include recursive structures.

## Test cases

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an `id` and a `documentation` sentence.

* [new-document-type-test-cases.json](https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/guides/client-guidance/tests/new-document-type-test-cases.json) and its [schema](https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/guides/client-guidance/tests/new-document-type-test-cases.schema.json): Serialization cases for document types and type registries. 6 tests.
