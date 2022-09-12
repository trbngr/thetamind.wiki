# `Blunt.Message.Schema.Fields`

- `embedded?` - true if `__schema__/2` defined

# `Blunt.Message.Schema.FieldDefinition`

`Config.schema_field_definitions` maps symbol to module using `define/2` (to avoid direct dependency?)
```elixir
config :blunt, schema_field_definitions: [App.MyFields]

defmodule App.MyFields do
  use Blunt.Message.Schema.FieldDefinition
  def define(:icon, opts), do: {App.EmbeddedIcon, opts}
end

defmodule App.Command do
  use Blunt.Command
  field :sticker, :icon
end

```

`@callback define(custom_type, opts :: keyword()) :: {ecto_type, opts :: keyword()}`

## `find_field_definition/2`

- `Config.schema_field_definitions` -> `(type, opts) => {ecto_type, opts}`


# `Blunt.Message.Schema`

## `generate/1`

Blunt fields | Ecto fields
  ---    | ---
 `:binary_id` | `Ecto.Schema.field Ecto.UUID`
 `:enum` | `Ecto.Enum`
 `{:array, :enum}` | `{:array, Ecto.Enum}`
 `{:array, type}` | `embeds_many or {:array, scalar_type}`
 `type` | `embeds_one or Ecto.Schema.field(type)`

# `Blunt.ValueObject`

Use as embeddable value object that lacks id.

```elixir
defmodule App.Location do
  use Blunt.ValueObject, require_all_fields?: true, create_jason_encoders?: true

  field :lat, :decimal
  field :long, :decimal
end
```