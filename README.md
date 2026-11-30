## OASIs

A search-based tool to assess and improve oracles in the form of Java Assertions.


---
## How to run:

Requirements: JDK 1.8 (`java` and `javac` on the `PATH`) and `bash`, on Linux or macOS.

Run run.sh file with `bash` from the root folder of this repository, with the following parameters (in this order):

1. Java class name

2. Source code location (relative to the repository root)

3. Method name
---
## Examples

Folder "Examples" has a class SimpleMethods with 4 methods. Each of these methods has an assertion. You can run OASIs on this methods following these commands:

```
bash run.sh SimpleMethods /Examples/src/ getMin
bash run.sh SimpleMethods /Examples/src/ abs
bash run.sh SimpleMethods /Examples/src/ addElementToSet
bash run.sh SimpleMethods /Examples/src/ incrementNumberAtIndex

```
## Related Publications

Gunel Jahangirova, David Clark, Mark Harman, and Paolo Tonella "Test oracle assessment and improvement", In Proceedings of the 25th International Symposium on Software Testing and Analysis (ISSTA 2016).

