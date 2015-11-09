#Hooks

### registerFeedMeMappingOptions

Provide HTML (in the form of `<option>` tags) for your field. Especially useful if your field has multiple bits of data, and each feed node maps to something different - an Address field for a good example.

Use the hook by creating a template file in your plugin, and referencing it in the hook. You may organise this file however you want.

    public function registerFeedMeMappingOptions()
    {
        return array(
            'myCustomField' => 'mycustomfield/_plugins/feedMeOptions',
        );
    }

The HTML can be as simple or complex as you like. You can freely use the macro below to keep things organised such as setting the selected state, but you're entirely free to write your own template code.

You'll have access to the following variables:

- `field` - A FieldType object for your field.
- `label` - The label for your option (default to field name).
- `value` - Your field handle.
- `key` - Text for the feed node to map to. For example `feedNode/item`.
- `feed` - The `FeedMe_FeedModel` model for your feed.

**Simple**

    {% set selected = '' %}

    {% if key in feed.fieldMapping | keys %}
        {% set selected = (feed.fieldMapping[key] == field.handle) ? 'selected' : '' %}
    {% endif %}

    <option {{ selected }} value="{{ field.handle }}">{{ label }}</option>

**Complex**

    {{ _self.generateOption('Address (Street)', 'street', field, key, feed) }}
    {{ _self.generateOption('Address (Street 2)', 'street2', field, key, feed) }}
    {{ _self.generateOption('Address (City)', 'city', field, key, feed) }}
    {{ _self.generateOption('Address (State/Province)', 'region', field, key, feed) }}
    {{ _self.generateOption('Address (Postal Code)', 'postalCode', field, key, feed) }}
    {{ _self.generateOption('Address (Country)', 'country', field, key, feed) }}

    {% macro generateOption(label, value, field, key, feed) %}
        {% set selected = '' %}
        {% set value = field.handle ~ '[' ~ value ~ ']' %}

        {% if key in feed.fieldMapping | keys %}
            {% set selected = (feed.fieldMapping[key] == value) ? 'selected' : '' %}
        {% endif %}

        <option {{ selected }} value="{{ value }}">{{ label }}</option>
    {% endmacro %}


### prepForFeedMeFieldType

Allows you to manipulate the data mapped to a specific field before being saved to an Entry. You will likely want to check for the correct field type, but you can manipulate any other field type should you choose to.

The below example is related to the Complex template example above, where field values are stored in sub-fields through `myCustomField[fieldData]`. As such, we need to extract the values in `[]`. Obviously the logic in this hook will very much depend on your field type.

**Parameters**

* `$field` _(FieldType)_ - A FieldType object of your field.
* `$data` _(array)_ - The modifiable array of data mapped from your feed to your field.
* `$handle` _(string)_ - The handle for the field, as specified in the `name` attribute in your `registerFeedMeMappingOptions` file.

    public function prepForFeedMeFieldType($field, &$data, $handle)
    {
        // Ensure it's your particular field field
        if ($field->type == 'myCustomField') {

            // Initialize content array
            $content = array();

            // Separate field handle & subfield handle
            if (preg_match('/^(.*)\[(.*)]$/', $handle, $matches)) {
                $fieldHandle    = $matches[1];
                $subFieldHandle = $matches[2];

                // Ensure address array exists
                if (!array_key_exists($fieldHandle, $content)) {
                    $content[$fieldHandle] = array();
                }

                // Set value to subfield of correct address array
                $content[$fieldHandle][$subFieldHandle] = $data[$fieldHandle];
            }

            // Modify data
            $data = $content;
        }
    }

### postForFeedMeFieldType

Should you need to modify the Entry's field data after mapping has taken place (and anything in `prepForFeedMeFieldType`), you can do so with this hook. Some fields need to perform some cleanup after the initial mapping (Super Table is a good example).

**Parameters**

- `$fieldData` _(array)_ - A modifiable array of content formatted and entry-ready.
****

    public function postForFieldType(&$fieldData)
    {
        foreach ($fieldData as $fieldHandle => $data) {
            // Do anything with $fieldData
        }
    }
