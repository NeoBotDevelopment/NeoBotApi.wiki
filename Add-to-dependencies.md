NeoBotApiはJitpackからMavenリポジトリとして開発者向けに提供されています。  
MavenやGradleを用いて依存関係にNeoBotApiを追加することができます。  

**Gradle**
```gradle
repositories {
	maven { url 'https://jitpack.io' }
}

dependencies {
        compileOnly 'com.github.NeoBotDevelopment:NeoBotApi:VERSION'
}
```

**Maven**
```xml
<repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>

<dependencies>
	<dependency>
	    <groupId>com.github.NeoBotDevelopment</groupId>
	    <artifactId>NeoBotApi</artifactId>
	    <version>VERSION</version>
	</dependency>
</dependencies>
```