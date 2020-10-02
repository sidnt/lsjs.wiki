on scala-jvm, we used sbt to declare dependencies  
and then we could use the import clause  
to bring-in/wire/use the dependency-provided apis

when writing scala targeting js,  
dependency on third party js libraries can be declared  
_currently_ via scalajs-bundler  

> scalajs-bundler is a module bundler for Scala.js projects that use npm packages: it bundles the .js file emitted by the Scala.js compiler with its npm dependencies into a single .js file executable by Web browsers. scalajs-bundler uses npm/yarn and webpack under the hood.

* add then enable, the scalajs-bundler dependency in the sjs sbt project
* then we can declare the `npmDependencies in Compile += "snabbdom" -> "0.5.3"`

great, dependencies are declared. how to use the apis provided by it?  
[like this](https://scalacenter.github.io/scalajs-bundler/cookbook.html#facade)