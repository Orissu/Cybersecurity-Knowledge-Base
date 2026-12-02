# Server side Template Injection (SSTI)

A Server Side Template Injection is a vulnerability that occurs when user input is injected into a template engine of an application. It can lead to data exposure, DoS, privilege escalation or RCE.

A SSTI occurs when a user input is unsafely incorporated into a server side template. A server side template is used to generate dynamic HTML. to have a SSTI we need to have template engines replacing placeholders with actual data and user input being treated as template code that can introduce harmful logic.
Some popular templates are Jinja2, Twig or Pug/Jade.
Template engines work by parsing template files which contain static content mixed with special syntax for dynamic content, replacing the dynamic parrts with data provided at runtime.

## PHP - Smarty

Smarty is a powerful template engine for PHP that allows to separatepresentation from business logic imroving application maintability and scalability. Smarty has the capacity to execute PHP functions, that can be exploited.

## NodeJS - Pug/Jade

Pug is used in Node.JS community for its concise HTML rendering and features (conditionals, iteration, loops...). It provides powerful tools for developers, but there is a high risk as we can execute JavaScript code directly within templates.
The Key vulnerability points are that Pug allows embedding javascript directly in templates using interpolation braces: `//{}`. Moreover, Pug provides default escaping for certain inputs, converting `<> or &` into their HTML entity equivalent to prevent XSS.

## Jinja2

Jina2 is known for its flexibility annd performance. It contains python-like expressions to be embedded within HTML. The security risks arise from insecure coding practices that allow user input in templates. The key vulnerability points are that Jinja@ evaluates expressions within curly braces `{{ }}` which can execute python code. Moreover, jinja2 has some features like template inheritance and importans that can be miused to execute unintended code.


SSTiMap is an automation tool capable of detection template engines and exploit the vulnerabilities automatically.
