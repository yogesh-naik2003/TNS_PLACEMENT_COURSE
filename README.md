# TNS_PLACEMENT_COURSE

Core Java practice programs and examples from the TNS placement training course, organized as an Eclipse project (`Corejavaprogram`) targeting **Java SE 21**.

## Project Structure

```text
TNS_PLACEMENT_COURSE/
├── README.md
└── Corejavaprogram/
    ├── .classpath
    ├── .gitignore          # Ignores /bin/
    ├── .project
    ├── .settings/          # Eclipse JDT settings (Java 21)
    └── src/
        ├── com/tns/
        │   └── jdbcprogram/
        └── com/tnsif/
            ├── Streamapiprograms/
            ├── abstraction/
            ├── collections/
            ├── comparator/
            ├── constructor/
            ├── exception/
            ├── finalvariable/
            ├── inheritance/
            ├── interfacedemo/
            ├── jdbcpro/
            ├── lambdaexpression/
            ├── multithreadingDemo/
            ├── overloading/
            ├── overloading1/
            ├── override/
            ├── pratice/
            ├── praticedemo/
            ├── program/
            ├── scanner/
            ├── setdemo/
            ├── staticprogram/
            ├── stringdemo/
            └── superkeyword/
```

## Packages & Topics (`116` Java files across `24` packages)

### Basics & User Input
| Package | Files | Topics Covered |
| --- | :---: | --- |
| `com.tnsif.pratice` | 5 | First program, widening & narrowing type casting (`Firstprogram`, `Second`, `Widening`, `Narrowing`, `package-info`) |
| `com.tnsif.scanner` | 3 | Reading input with `Scanner` and tax calculation (`Person`, `Taxcalucation`, `Exec`) |
| `com.tnsif.staticprogram` | 5 | Static variables, methods, and static blocks (`Employee`, `Student1`, `Staticblockdemo`, `Demo`, `Demo1`) |
| `com.tnsif.finalvariable` | 3 | `final` variables and methods (`Finalvariable`, `Finalmethod`, `FinalmethodDemo`) |
| `com.tnsif.stringdemo` | 7 | `String` immutability, comparison (`==`, `equals`, `equalsIgnoreCase`, `compareTo`), and `StringBuffer` (`Testimmutable`, `Equaloperator`, `EqualsDemo`, `IgnorecaseDemo`, `CompareDemo`, `StringBufferDemo`, `Demo`) |

### Object-Oriented Programming (OOP)
| Package | Files | Topics Covered |
| --- | :---: | --- |
| `com.tnsif.program` | 2 | Encapsulation (`Encapsulation`, `Exce`) |
| `com.tnsif.constructor` | 2 | Constructors (`Customer`, `CustomerDemo`) |
| `com.tnsif.inheritance` | 3 | Single-level inheritance (`Citizen`, `Student`, `Singlelevelinheritence`) |
| `com.tnsif.superkeyword` | 2 | Using the `super` keyword (`SuperDemo`, `Demo`) |
| `com.tnsif.overloading` | 2 | Method overloading (`Addition`, `Testoverloading`) |
| `com.tnsif.overloading1` | 2 | Constructor overloading (`Point`, `package-info`) |
| `com.tnsif.override` | 3 | Method overriding (`Rbi`, `Sbi`, `OverrideDemo`) |
| `com.tnsif.abstraction` | 3 | Abstract classes and methods (`Shape`, `Square`, `Demo`) |
| `com.tnsif.interfacedemo` | 15 | Interfaces, multiple inheritance via interfaces, and nested interfaces (`Bank`, `SBI`, `PNB`, `Character`, `Weapon`, `Warrior`, `ParentInterface`, `Childinterface`, `Myinterface`, `Nestedinterface`, `Testinterface`, `Excecute`, `Test`, `Demo`, `Demo1`) |

### Exception Handling & Multithreading
| Package | Files | Topics Covered |
| --- | :---: | --- |
| `com.tnsif.exception` | 13 | `try`/`catch`, nested `try` blocks, `throws`, and user-defined exceptions (`withoutexception`, `Division`, `NestedTryblock`, `NestedDemo`, `ThrowsDemo`, `Age`, `Userdefined`, `Userdemo`, `Test`, `Test1`, `Test2`, `TestDemo`, `Demo`) |
| `com.tnsif.multithreadingDemo` | 7 | Extending `Thread`, implementing `Runnable`, and synchronization (`ExtendingThread`, `ImplementingRunnable`, `Tsynch`, `T`, `Example`, `Main`, `Praticeprogram`) |
| `com.tnsif.praticedemo` | 2 | Basic `Thread` practice (`Good`, `Hi`) |

### Collections, Lambdas & Stream API
| Package | Files | Topics Covered |
| --- | :---: | --- |
| `com.tnsif.collections` | 11 | `List`, `ArrayList`, `Vector`, `Stack`, autoboxing, and unboxing (`ListExample`, `ArraylistExample`, `VectorDemo`, `Stackdemo`, `Autoboxing`, `Unboxing`, `Laptop`, `Demo`, `Demo1`, `h`, `hvs`) |
| `com.tnsif.setdemo` | 3 | `Set` operations and `TreeSet` (`SetDemo`, `SetOperation`, `Treesetdemo`) |
| `com.tnsif.comparator` | 4 | Custom sorting with `Comparator` (`Student`, `SortbyName`, `SortbyRollno`, `Demo`) |
| `com.tnsif.lambdaexpression` | 7 | Functional interfaces and lambda expressions (`Message`, `Cube`, `Square`, `LambdaDemo`, `ParameterDemo`, `LambdaCollection`, `TestDemo`) |
| `com.tnsif.Streamapiprograms` | 6 | Java Stream API, `Predicate`, `Consumer`, `reduce`, and `skip` (`Product`, `PredicateDemo`, `ConsumerDemo`, `JavaStreamexample`, `ReduceDemo`, `Skipexample`) |

### JDBC
| Package | Files | Topics Covered |
| --- | :---: | --- |
| `com.tns.jdbcprogram` | 4 | PostgreSQL & MySQL JDBC `Statement` and `PreparedStatement` examples (`j`, `Jdbcselect`, `praticedemo`, `Preparedstatementdemo`) |
| `com.tnsif.jdbcpro` | 2 | MySQL JDBC select and `PreparedStatement` examples (`Jdbcselect`, `Preparedstatement`) |

## Prerequisites

- **JDK 21** (project compliance is set to Java 21)
- **Eclipse IDE** (optional, recommended for importing `Corejavaprogram` directly)
- For the **JDBC packages** only:
  - MySQL server + MySQL Connector/J (`mysql-connector-java-8.0.13.jar` is referenced in `.classpath`)
  - PostgreSQL server + PostgreSQL JDBC driver (`postgresql-42.7.4.jar` is referenced in `.classpath`)

> **Note:** `Corejavaprogram/.classpath` contains machine-specific paths for the MySQL and PostgreSQL JARs. Update those build-path entries in Eclipse if you plan to run the JDBC programs on another machine.

## How to Run

### Using Eclipse
1. Open Eclipse and choose **File → Import → General → Existing Projects into Workspace**.
2. Select the `Corejavaprogram` folder inside this repository and finish the import.
3. Right-click any class with a `main` method and select **Run As → Java Application**.

### Using Command Line (Non-JDBC Programs)
```bash
cd Corejavaprogram
javac -d bin src/com/tnsif/abstraction/*.java
java -cp bin com.tnsif.abstraction.Demo
```

### Using Command Line (JDBC Programs)
Include the MySQL or PostgreSQL driver JAR on the classpath:
```bash
cd Corejavaprogram
javac -cp path/to/driver.jar -d bin src/com/tnsif/jdbcpro/*.java
java -cp "bin;path/to/driver.jar" com.tnsif.jdbcpro.Jdbcselect
```
*(Use `:` instead of `;` as the classpath separator on Linux/macOS.)*
