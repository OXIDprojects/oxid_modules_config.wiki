Welcome to the oxid_modules_config wiki!

This Module can be used to export and import oxid configuration.
Use it when you have multiple stages (development, integration, staging and live system) and you share the same base configuration across all systems.

# Usage

## export
oxid config:export --env="integration"

## import
warning always use with care, it will overwrite a all settings.
Make sure you have exported the configuration before, and you are working on the correct system.

oxid config:import --env="integration"
