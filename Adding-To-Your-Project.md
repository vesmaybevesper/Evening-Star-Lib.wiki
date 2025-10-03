**Repository:**
Add the following to your repositories section:

`
repositories {
	maven { url = "https://api.modrinth.com/maven"}
}
`

**Dependency:**
Add the following to your dependencies section, replacing <VERSION> with the target version, which can be found on [Modrinth](https://modrinth.com/mod/eveningstarlib/versions):

`dependencies {
	modImplementation ("maven.modrinth:eveningstarlib:<VERSION>")
}`