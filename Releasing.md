### Prerequisites
- Maven 3
- Ant 1.8.2
- Subversion 1.6

### Steps
0. Determine the version number to release by looking at the parent POM.
1. In the repository root directory, execute `mvn clean install`.
2. Change into `org.projectusus.updatesite` and execute `ant merge`.
3. Change into `svn` and execute `svn commit -m "Release <X.Y.Z>"` (replace `X.Y.Z` with the real version number).