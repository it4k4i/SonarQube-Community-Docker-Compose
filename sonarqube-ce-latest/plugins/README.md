# Plugins for SonarQube

Place your SonarQube plugins here (Release versions only).

## Example

You can use the C++ plugin as an example:  
https://github.com/SonarOpenCommunity/sonar-cxx/releases/tag/cxx-2.2.1

## How to use

1. Download the `.jar` file of the plugin.
2. Copy it into this `plugins/` folder.
3. Restart the SonarQube container to load the new plugin.

```
sonarqube-ce-latest/
├─ docker-compose.yml
├─ plugins/
│  ├─ sonar-cxx-plugin-2.2.1.jar
│  ├─ README.md
```

**Tip:** Only use release versions to ensure stability.
