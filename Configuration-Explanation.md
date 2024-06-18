Welcome to the configuration section of our plugin’s wiki page. This part of the documentation is designed to help you understand the various settings and options available in our plugin, ensuring you can tailor it to your specific needs.

## settings config
### level
The level option in the settings configuration is an integer value that sets the logging level for the plugin. This determines the verbosity of the log output. The levels are defined as follows:

* 0 (severe): Logs all critical errors. It’s the most restrictive level, capturing only serious issues.
* 1 (warn): Captures warnings that are not critical but may require attention.
* 2 (info): Provides informational messages about the operation of the plugin.
* 3 (debug): Used for detailed debug information, useful during development or troubleshooting.

***

### serializer
The serializer option defines the method used to serialize and deserialize the configuration data. Each method has its own use cases and advantages:

* `LEGACY_AMPERSAND`: Utilizes the ampersand & symbol to denote color codes in strings. It’s a legacy method often used for compatibility with older systems.
* `LEGACY_SECTION`: Similar to LEGACY_AMPERSAND, but uses the section symbol § for color codes.
* `MINIMESSAGE`: Allows for rich formatting using a mini-message format, which is more expressive and supports advanced features like gradients and decorations.
* `GSON`: Employs Google’s GSON library to serialize objects to JSON format. It’s a modern approach that provides flexibility and readability.
* `GSON_DOWNSAMPLING`: A variant of GSON that reduces the precision or detail of the data to decrease the size of the serialized output.

***

## messages config