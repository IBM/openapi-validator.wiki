# Comparing available validation/linting rules to Spectral

##### operations

| Rule          | Description | spectral |
| ---------------------------- | ----------------------------------------------------------------------------------- | -------- |
| unused_tag                   | Flag a tag that is in operations and not listed in `tags` on the top level.         | Community |
| no_operation_id              | Flag any operations that do not have an `operationId` field.                        | oas:operation-operationId |
| operation_id_case_convention | Flag any `operationId` that does not follow a given case convention.                |  |
| static | Every operation must have a unique operationId | oas:operation-operationId-unique |
| no_summary                   | Flag any operations that do not have a `summary` field.                             | |
| no_array_responses           | Flag any operations with a top-level array response.                                | |
| parameter_order              | Flag any operations with optional parameters before a required param.               | |
| no_request_body_content      | [Flag any operations with a `requestBody` that does not have a `content` field.][3] | |
| no_request_body_name         | Flag any operations with a non-form `requestBody` that does not have a name set with `x-codegen-request-body-name`. | |

##### parameters
| Rule                        | Description                                                              | Spectral   |
| --------------------------- | ------------------------------------------------------------------------ | ------ |
| required_param_has_default  | Flag any required parameter that specifies a default value.              | |
| no_parameter_description    | Flag any parameter that does not contain a `description` field.          | oas3-parameter-description |
| param_name_case_convention  | Flag any parameter with a `name` field that does not follow a given case convention. | |
| invalid_type_format_pair    | Flag any parameter that does not follow the [data type/format rules.][2] | |
| content_type_parameter      | [Flag any parameter that explicitly defines a `Content-Type`. That should be defined by the `consumes` field.][2] | |
| accept_type_parameter       | [Flag any parameter that explicitly defines an `Accept` type. That should be defined by the `produces` field.][2] | |
| authorization_parameter     | [Flag any parameter that explicitly defines an `Authorization` type. That should be defined by the `securityDefinitions`/`security` fields.][2] | |
| no_in_property              | Flag any parameter that does not define an `in` property.                         | |
| invalid_in_property         | Flag any parameter that has an invalid `in` property.                             | |
| missing_schema_or_content   | Flag any parameter that does not define its data type with `schema` or `content`. | |
| has_schema_and_content      | Flag any parameter that defines data type with both `schema` and `content`.       | |

##### paths
| Rule                        | Description                                                                                                  | Spectral   |
| --------------------------- | ------------------------------------------------------------------------------------------------------------ | ------ |
| missing_path_parameter      | For a path that contains path parameters, flag any operations that do not correctly define those parameters. | |
| snake_case_only             | Flag any path segment that does not use snake case.                                                          | |
| paths_case_convention       | Flag any path segment that does not follow a given case convention. snake_case_only must be 'off' to use.    | |

##### [responses][4]
| Rule                      | Description                                                  | Spectral |
| ------------------------- | ------------------------------------------------------------ | ---- |
| inline_response_schema    | Flag any response object with a schema that doesn't reference a named model. | |
| no_response_codes         | Flag any response object that has no valid response codes.   | |
| no_success_response_codes | Flag any response object that has no success response codes. | |

##### schemas
| Rule                        | Description                                                                   | Spectral     |
| --------------------------- | ----------------------------------------------------------------------------- | -------- |
| invalid_type_format_pair    | Flag any schema that does not follow the [data type/format rules.][2]         |   |
| snake_case_only             | Flag any property with a `name` that is not lower snake case.                 |   |
| no_schema_description       | Flag any schema without a `description` field.                                |  oas3:model_description |
| no_property_description     | Flag any schema that contains a 'property' without a `description` field.     | shared   |
| description_mentions_json   | Flag any schema with a 'property' description that mentions the word 'JSON'.  |   |
| array_of_arrays             | Flag any schema with a 'property' of type `array` with items of type `array`. |   |
| property_case_convention    | Flag any property with a `name` that does not follow a given case convention. snake_case_only must be 'off' to use. | |
| enum_case_convention        | Flag any enum with a `value` that does not follow a given case convention. snake_case_only must be 'off' to use.    | |

##### security_definitions
| Rule                        | Description                                                                           | Spec   |
| --------------------------- | ------------------------------------------------------------------------------------- | ------ |
| unused_security_schemes     | Flag any security scheme defined in securityDefinitions that is not used in the spec. | |
| unused_security_scopes      | Flag any security scope defined in securityDefinitions that is not used in the spec.  | |

##### security
| Rule                             | Description                                                  | Spec   |
| -------------------------------- | ------------------------------------------------------------ | ------ |
| invalid_non_empty_security_array | Flag any non-empty security array this is not of type OAuth2 | |

##### walker
| Rule                          | Description                                                                  | Spec   |
| ----------------------------- | ---------------------------------------------------------------------------- | ------ |
| no_empty_descriptions         | Flag any `description` field in the spec with an empty or whitespace string. | |
| has_circular_references       | Flag any circular references found in the API document.                      | |
| $ref_siblings                 | Flag any properties that are siblings of a `$ref` property.                  | |
| duplicate_sibling_description | Flag descriptions sibling to `$ref` if identical to referenced description.  | |
| incorrect_ref_pattern        | Flag internal `$ref` values that do not point to the section they should (e.g. referencing `parameters` from a `schema` field). | |

[1]: https://github.com/OAI/OpenAPI-Specification/blob/master/versions/2.0.md#dataTypeFormat
[2]: https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.0.md#parameter-object
[3]: https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.0.md#requestBodyObject
[4]: https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.0.md#responseObject

