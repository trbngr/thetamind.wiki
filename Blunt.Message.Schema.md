# Blunt.Message.Schema.Fields

- `embedded?` - true if `__schema__/2` defined

# Blunt.Message.Schema.FieldDefinition

`@callback define(custom_type, opts :: keyword()) :: {ecto_type, opts :: keyword()}`

## find_field_definition/2

- `Config.schema_field_definitions` -> `(type, opts) => {ecto_type, opts}`

# Blunt.Message.Schema

## generate/1
Blunt fields | Ecto fields
  ---    | ---
 `:binary_id` | `Ecto.Schema.field Ecto.UUID`
 `:enum` | `Ecto.Enum`
 `{:array, :enum}` | `{:array, Ecto.Enum}`
 `{:array, type}` | `embeds_many or {:array, scalar_type}`
 `type` | `embeds_one or Ecto.Schema.field(type)`