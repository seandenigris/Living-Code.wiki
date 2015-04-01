## Sending Messages vs. Calling functions - Why Does It Matter?
* Debugger-Driven Development is possible because of message sending. By default, objects handle messages by checking against implemented methods or signaling DNU, which is trapped by the debugger. In C++, the code wouldn't even compile to give you a debugger because it is looking for a particular function to call.
* Method Wrappers
* Proxies