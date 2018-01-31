# Packaging definition regulation
* All packaging starting with com.github.andyshao
* All addition support class put in smile package name definition. 
  e.g. Support Array use ArrayOperation.java support it. 
  Because of Array.java in package java.lang then ArrayOperation.java put in 
  package com.github.andyshao.lang -- Just use com.github.andyshao replace java
* Use com.github.andyshao replace with java, com.github.andyshaox replace with javax

# Addition package
* com.github.andyshao.arithmetic for generic arithmetic support
* com.github.andyshao.asm for ASM framework support
* com.github.andyshao.structure for generic structure support
* com.github.andyshao.exception for a kind of design for return type and exception process
* com.github.andyshao.lock support for: distribution lock , repeat checking , etc ...
* com.github.andyshao.proxy support for unity dynamic proxy simplify package
* com.github.andyshao.run support a kind of running support for java class initial sequence computing tools
* com.github.andyshao.system - A series of GearXX.jar command support tools
* com.github.andyshao.util - A series of tools class 
