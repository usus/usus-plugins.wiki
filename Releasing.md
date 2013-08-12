### Prerequisites
- Maven 3
- Ant 1.8.2
- Subversion 1.6

### Steps
1. Determine the version number to release by looking at the parent POM.  
   If it says `0.7.3-SNAPSHOT` the version number will most likely be `0.7.3`.
2. In the repository root directory, execute `mvn clean install`.
3. Change into `org.projectusus.updatesite` and execute `ant merge`.
4. Change into `svn` and execute `svn commit -m "Release X.Y.Z"` (replace `X.Y.Z` with the real version number).