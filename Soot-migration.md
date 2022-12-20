# Soot migration

Terminology:

|                                                                                                                                      | Soot                     | JacoDB             |
|--------------------------------------------------------------------------------------------------------------------------------------|--------------------------|--------------------|
| [bytecode storage](https://github.com/UnitTestBot/jacodb/wiki/Soot-migration#create-storage)                                         | -                        | JacoDB             |
| [scope of visible classes](https://github.com/UnitTestBot/jacodb/wiki/Soot-migration#create-storage)                                 | Scene                    | JcClasspath        |
| [class](https://github.com/UnitTestBot/jacodb/wiki/Soot-migration#find-class)                                                        | SootClass                | JcClassOrInterface |
| class method                                                                                                                         | SootMethod               | JcMethod           |
| class field                                                                                                                          | SootField                | JcField            |
| type (with generics substitution)                                                                                                    | -                        | JcJvmType          |
| [3-address bytecode representation](https://github.com/UnitTestBot/jacodb/wiki/Soot-migration#get-3-address-bytecode-representation) | JimpleBody               | JcRawInstList      |
| [control flow graph](https://github.com/UnitTestBot/jacodb/wiki/Soot-migration#get-control-flow-graph)                               | ClassicCompleteUnitGraph | JcGraph            |
| [class hierarchy](https://github.com/UnitTestBot/jacodb/wiki/Soot-migration#hierarchy)                                               | Hierarchy                | HierarchyExt       |
| [call graph](https://github.com/UnitTestBot/jacodb/wiki/Soot-migration#call-graphusages)                                             | CallGraph                | UsagesExt          |

# Recommendations
 
1. do not forget to close resource: `JcClasspath`, `JacoDB`. 
2. Creating classpath is a heavy operation involving I/O. All jars/folders passed to classpath are checked for:
   1. processed before
   2. has changed since processed before
   3. processing if they are not processed
   As a result good code should try to reuse classpath instance. After that it's recommended to call `close` method to take JacoDB possibility to delete processed resources that are out-of-date with file-system  
3. If there is a chance that code will call for class hierarchies then it's better to install `InMemoryHierarchy` feature.
4. Persist data in file system is usable if your code base is huge enough or live after process restart is possible.
5. Install only features that are required for this database.

# Operations

### create storage

<table>
<tr>
    <td></td>
    <td></td>
</tr>
<tr>
   <td>Soot</td>
   <td>

   ```java
   // points to specific runtime version
   G.v().initJdk(new G.JreInfo(location, version)); 
   Options options = Options.v();
   options.set_soot_classpath(files);
   Scene.v().loadNecessaryClasses();
   PackManager.v().runPacks();
   ```
   </td>
</tr>
<tr>
   <td>JacoDB(Java)</td>
   <td>

   ```java
   var db = JacoDB.async(new JcSettings()
       // points to specific runtime version
        .useJavaRuntime(runtimeFolder)
       // jars to process
        .loadByteCode(Lists.newArrayList(jar1, jar2))
       // persist all information to improve performance between restarts
        .persistent("/home/user/jcdb.db", false)
   ).get();
   var classpath = db.asyncClasspath(listOf(jar1)).get();
   ```
   </td>
</tr>
<tr>
   <td>JacoDB(Kotlin)</td>
   <td>

   ```kotlin
   val db = jacodb {
       // points to specific runtime version
       useJavaRuntime(runtimeFolder)
       // jars to process
       loadByteCode(listOf(jar1, jar2))
       // persist all information to improve performance between restarts
       persistent(location = "/home/user/jcdb.db", clearOnStart = false)
   }
   val classpath = db.classpath(listOf(jar1))
   ```
   </td>
</tr>
</table>

### find class

<table>
<tr>
   <td>Soot</td>
   <td>
   
   ```java
   SootClass clazz = Scene.v().getSootClass("java.lang.String");
   ```
   </td>
</tr>
<tr>
   <td>JacoDB(Java)</td>
   <td>
   
   ```java
   var clazz = classpath.findClassOrNull("java.lang.String")
   ```
   </td>
</tr>
<tr>
   <td>JacoDB(Kotlin)</td>
   <td>
   
   ```kotlin
   val clazz = classpath.findClassOrNull("java.lang.String")
   ```
   </td>
</tr>
</table>


### Get 3-address bytecode representation

<table>
<tr>
   <td>Soot</td>
   <td>
   
   ```java
   SootClass clazz = Scene.v().getSootClass("java.lang.String");
   clazz.getMethod("length", Lists.emptyList()).retrieveActiveBody()
   ```
   </td>
</tr>
<tr>
   <td>JacoDB(Java)</td>
   <td>

   ```java
   var clazz = classpath.findClassOrNull("java.lang.String");
   Api.findMethodOrNull(clazz, "length").instructionList();
   ```
   </td>
</tr>
<tr>
   <td>JacoDB(Kotlin)</td>
   <td>

   ```kotlin
   val clazz = classpath.findClassOrNull("java.lang.String") ?: throw  IllegalStateException()
   classpath.findMethodOrNull("length").instructionList()
   ```
   </td>
</tr>
</table>

### Get control flow graph

<table>
<tr>
   <td>Soot</td>
   <td>
   
   ```java
   new ClassicCompleteUnitGraph(sootMethod.getActiveBody());
   ```
   </td>
</tr>
<tr>
   <td>JacoDB(Java)</td>
   <td>
   
   ```java
   var cfg = jcMethod.instructionList().graph()
   ```
   </td>
</tr>
<tr>
   <td>JacoDB(Kotlin)</td>
   <td>
   
   ```kotlin
   val cfg = jcMethod.instructionList().graph()
   ```
   </td>
</tr>
</table>


### Hierarchy

<table>
<tr>
   <td>Soot</td>
   <td>
   
   ```java
   Hierarchy h = new Hierarchy();
   h.getDirectSubclassesOf(clazz);
   h.getDirectSubinterfacesOf(clazz);
   ```
   </td>
<tr>
   <td>JacoDB(Java)</td>
   <td>
   
   
   ```java
      var db = JacoDB.async(new JcSettings()
        .install(InMemoryHierarchy.INSTANCE)
      ).get();
      val ext = classpath.asyncHierarchy().get();
      ext.findSubClasses(clazz, allHierarchy = true)
      ext.findOverrides(method)
   ```
   </td>
</tr>
<tr>
   <td>JacoDB(Kotlin)</td>
   <td>
   
   
   ```kotlin
   val db = jacodb {
       // highly recommend to install this extension
       install(InMemoryHierarchy)
   }
   
   val ext = classpath.hierarchyExt()
   ext.findSubClasses(clazz, allHierarchy = true)
   ext.findOverrides(method)
   ```
   </td>
</tr>
</table>

### Call graph/Usages

<table>
<tr>
   <td>Soot</td>
   <td>
   
   ```java
   CallGraph cg = new CallGraph();
   cg.edgesInto(edge);
   cg.edgesOutOf(edge);
   ```
   </td>
<tr>
   <td>JacoDB(Java)</td>
   <td>
   
   ```java
      var db = JacoDB.async(new JcSettings()
        // highly recommend to install InMemoryHierarchy extension
        .install(InMemoryHierarchy.INSTANCE, Usages.INSTANCE)
        ).get(); 
        
      var ext = classpath.asyncUsages();
      ext.findUsages(field, FieldUsageMode.READ);
      ext.findUsages(field, FieldUsageMode.WRITE);
      ext.findUsages(method);
   ```
   </td>
</tr>
<tr>
   <td>JacoDB(Kotlin)</td>
   <td>
   
   ```kotlin
   val db = jacodb {
       // highly recommend to install InMemoryHierarchy extension
       install(Usages, InMemoryHierarchy)
   }
   
   val ext = classpath.usagesExt()
   ext.findUsages(field, FieldUsageMode.READ)
   ext.findUsages(field, FieldUsageMode.WRITE)
   ext.findUsages(method)
   ```
   </td>
</tr>
</table>
