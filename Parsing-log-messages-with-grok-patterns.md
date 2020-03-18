Grok is a great way to parse unstructured log data into something more structured that we can convert to anodot metrics.

Grok works by combining text patterns into something that matches your logs.

The syntax for a grok pattern is `%{SYNTAX:SEMANTIC}`

The `SYNTAX` is the name of the pattern that will match your text. For example, `3.44` will be matched by the `NUMBER` pattern and `55.3.244.1` will be matched by the `IP` pattern. 

The `SEMANTIC` is the identifier you give to the piece of text being matched. For example, `3.44` could be the duration of an event, so you could call it simply duration. Further, a string `55.3.244.1` might identify the client making a request.

For the above example, grok pattern will look like this:
```
%{NUMBER:duration} %{IP:client}
```

*Example*:

Let's create a grok pattern for this message:
```
55.3.244.1 GET /index.html 15824 0.043
```
