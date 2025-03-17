# github workflows stuff

## actions

1) checkout code from git repo:

https://github.com/actions/checkout

```
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
```

2) setup java JDK

https://github.com/actions/setup-java

```
    steps:
    - name: Set up JDK
      uses: actions/setup-java@v4
      with:
        java-version: '21'  # Adjust to your Java version
        distribution: 'temurin'  # Or 'zulu', 'temurin', etc.
```

3) setup maven

https://maven.apache.org/download.cgi

```
    steps:
    - name: Set up Maven
      uses: actions/setup-java@v4
      with:
        java-version: '21'
        maven-version: '3.9.9'
```

4) Configure maven settings.xml

Explanation separately:

**GitHub Secrets**: The credentials (SONATYPE_USERNAME and SONATYPE_PASSWORD) are stored in GitHub Secrets, which you should configure in your GitHub repository's settings under **Secrets**.

```
    steps:
    - name: Configure Maven settings.xml
      run: |
        mkdir -p ~/.m2
        echo "<settings>
          <servers>
            <server>
              <id>sonatype-nexus-staging</id>
              <username>${{ secrets.SONATYPE_USERNAME }}</username>
              <password>${{ secrets.SONATYPE_PASSWORD }}</password>
            </server>
          </servers>
        </settings>" > ~/.m2/settings.xml
```

5) build and publish to sonatype:

```
    steps:
    - name: Build and publish to Sonatype
      run: mvn clean deploy -DskipTests -P release
```

6) Release to Sonatype (Central)

```
    - name: Release to Sonatype (Central)
      run: mvn nexus-staging:release -DnexusUrl=https://s01.oss.sonatype.org -DnexusStagingProfileId=<your-profile-id>
```