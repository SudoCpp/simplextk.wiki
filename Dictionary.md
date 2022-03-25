### Purpose

The purpose of the dictionary class is to hold key/value pairs. For a value to be a key it needs to support the std hash function or be a number. This means that the std::string and simplex::string are both supported.

To create it you will need to specify both types. Example:

`Dictionary<string,object> dictionary {};`

Values can be added using the `add` method.

