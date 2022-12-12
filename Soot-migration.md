# Soot migration

Terminology:

|                                   | Soot                     | JacoDB             |
|-----------------------------------|--------------------------|--------------------|
| bytecode storage                  | -                        | JacoDB             |
| scope of visible classes          | Scene                    | JcClasspath        |
| class                             | SootClass                | JcClassOrInterface |
| class method                      | SootMethod               | JcMethod           |
| class field                       | SootField                | JcField            |
| type (with generics substitution) | -                        | JcJvmType          |
| 3-address bytecode representation | JimpleBody               | JcRawInstList      |
| Control flow graph                | ClassicCompleteUnitGraph | JcGraph            |

# Operations

### create storage

<table>
<tr>
    <td> Soot </td>
    <td> JacoDB </td>
</tr>
<tr>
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
    <td> Soot </td>
    <td> JacoDB </td>
</tr>
<tr>
<td>

```java
SootClass clazz = Scene.v().getSootClass("java.lang.String");
```
</td>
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
    <td> Soot </td>
    <td> JacoDB </td>
</tr>
<tr>
<td>

```java
SootClass clazz = Scene.v().getSootClass("java.lang.String");
clazz.getMethod("length", Lists.emptyList()).retrieveActiveBody()
```
</td>
<td>

```kotlin
val clazz = classpath.findClassOrNull("java.lang.String") ?: throw  IllegalStateException()
classpath.findMethod("length").instructionList()
```
</td>
</tr>
</table>

### Get control flow graph

<table>
<tr>
    <td> Soot </td>
    <td> JacoDB </td>
</tr>
<tr>
<td>

```java
ClassicCompleteUnitGraph graph = new ClassicCompleteUnitGraph(sootMmthod.getActiveBody());
```
</td>
<td>

```kotlin
val cfg = jcMethod.instructionList().graph()
```
</td>
</tr>
</table>


