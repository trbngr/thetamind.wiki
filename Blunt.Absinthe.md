# Blunt.Absinthe.Type

- `app_configured_type_mapping(type)` => `config :blunt, :absinthe, type_mappings: [ecto_type: :absinthe_type]`
- `option_configured_type_mapping(name)` => `arg_types: [field_name: :absinthe_type]`

- `from_message_field`
  - `:map` -> `opts || app || raise`
  - `{:array, type}` -> `list_of(type)` ignore `field_opts`
  - `Ecto.Enum` -> `:enum`
  - `:enum` ->  `opts || raise`
  - `:binary_id` -> `:id`
  - `Ecto.UUID` -> `:id`
  - `:utc_datetime` -> `:datetime`
  - `_` -> `opts || app || type`

# Blunt.Absinthe.MutationTest

- `derive_object(Blunt.ValueObject) => Absinthe.Type.Object`

# Blunt.Absinthe.Test.SchemaTypes

- `derive_enum :gender, {CreatePerson, :gender}`
- `derive_query GetPerson, :person,
      arg_transforms: [
        id: &Function.identity/1
      ]`
- `derive_mutation_input(UpdatePerson, arg_types: [gender: :gender])`
- `derive_mutation CreatePerson, :person, arg_types: [gender: :gender]`
- `derive_mutation UpdatePerson, :person, input_object: true`