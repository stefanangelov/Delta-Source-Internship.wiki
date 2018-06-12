# What is java
Java is a programming language and computing platform first released by Sun Microsystems in 1995. There are lots of applications and websites that will not work unless you have Java installed, and more are created every day. Java is fast, secure, and reliable. From laptops to datacenters, game consoles to scientific supercomputers, cell phones to the Internet, Java is everywhere!

# Installations
For this internship, we decided to use latest LTS version on Java. Right now the latest version is Java 8. Open the terminal and run `sudo apt install openjdk-8-jdk`, then verify if the installation is correct by `java --version`.
Don't forget to set JAVA_HOME Environment Variable, you can do it by following commands.
1. Open your terminal and execute `sudo nano /etc/environment`
2. At the end of this file, add the following line, making sure to replace the highlighted path with your own copied path. `JAVA_HOME="/usr/lib/jvm/java-8-oracle"` then save your changes(It is not just ctrl+s, you need to use custom command for nano)
3. Reload configuration by this command `source /etc/environment`
4. Verify if everything is ok with `echo $JAVA_HOME`