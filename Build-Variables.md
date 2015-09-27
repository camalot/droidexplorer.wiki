This describes some of the MSBuild variables that are used when building Droid Explorer

| Name | Type | Default |
|---------|----------|----------|
| **CI** | <code>boolean</code> | <code>false</code> |
| Indicates if this build is running in a CI environment. |
| **CI_BUILD_MAJOR** | <code>integer</code> | <code>0</code> |
| The version major value |
| **CI_BUILD_MINOR** | <code>integer</code> | <code>10</code> |
| The version minor value |
| **CI_BUILD_NUMBER** | <code>integer</code> | <code>0</code> |
| The version build value. In a CI environment this is maintained there, and incremented with each build. |
| **CI_BUILD_REVISION** | <code>integer</code> | <code>0</code> |
| The version revision value. In a CI environment this value is calculated as <code>DayOfTheYear</code> + <code>Year("YY")</code>. Example: 09/27/2015 is day 270, the revision is <code>27015</code> |
| **CI_BUILD_VERSION** | <code>string</code> | <code>0.10.0.0</code> |
| The full version string. |
| **CI_PROJECT_NAME** | <code>string</code> | <code>DroidExplorer</code> |
| The name of the Project |
| **CI_PROJECT_FRIENDLY_NAME** | <code>string</code> | <code>Droid Explorer</code> |
| The friendlier name, to include spaces. |
| **CI_ARTIFACT_PATH** | <code>string</code> | <code>&lt;ProjectBin&gt;</code> |
| The path where the artifacts are created |
| **CI_PROJECT_PATH** | <code>string</code> | <code>&lt;ProjectRoot&gt;</code> |
| Where the repository is cloned to. |
| **CI_BUILD_CONDITION** | <code>string</code> | <code>Local</code> |
| Indicates what triggered the build: <ul><li>Local</li><li>Scheduled</li><li>Forced</li><li>Rebuild</li><li>Tag</li><li>PullRequest</li></ul> |