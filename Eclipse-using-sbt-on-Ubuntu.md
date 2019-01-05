**1. Make sure java is Installed**
`$ javac -version`
`javac 1.8.0_191`
 
**2. Install SBT**
`echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list`
`sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823`
`sudo apt-get update`
`sudo apt-get install sbt`
`sbt --version`

**3. Install scala-ide**
Download from http://scala-ide.org/

**4. SBT configuration**
`Create a project folder inside code dir, name it HelloSpark.mkdir HelloSpark`
`Create plugins.sbt`
`Add addSbtPlugin("com.typesafe.sbteclipse" % "sbteclipse-plugin" % "5.2.4")`

**5. Project creation**
`cd HelloSpark`
`mkdir -p src/main/scala`
`vim src/main/scala/hello.scala`

`object Hello {`

`def main(args : Array[String]) = {`
`println(“Hello World”)`
`}`
`}`

Create a build.sbt file inside the HelloSpark directory.

**6. vim build.sbt**

`name := "Hello World"`

`version := "1.0"`

`scalaVersion := "2.11.0"`

`// https://mvnrepository.com/artifact/org.apache.spark/spark-core`
`libraryDependencies += "org.apache.spark" %% "spark-core" % "2.4.0"`

**7. Package Creation using sbt**
**cd HelloSpark**
**sbt package**

**8. Create eclipse project**
**sbt eclipse**

**9. Import Project as existing project in scala-ide**