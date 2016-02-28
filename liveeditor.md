# LiveEditor

<!-- toc -->

<br>

The LiveEditor is a JavaScript based Web-Application based on the [CodeMirror](https://github.com/codemirror/codemirror) Library. 
The Element is created with the configuration written in

* [GIT ROOT]/website/js/liveeditor/LiveEditor.js
 

and can like that easily included as an iframe into other pages.

Just include this JavaScript file in a new page, including the dependencies of codemirror and you are good to go. To initialize the live Editor, have a look at the example below.

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Live Editor</title>
    <link href="../../../../css/HTMLiveCode.css" rel="stylesheet" />
    <link href="../../codemirror/codemirror.css" rel="stylesheet" />
    <link href="../../codemirror/theme/bright.css" rel="stylesheet" />
    <link href="../../codemirror/theme/dark.css" rel="stylesheet" />
    <script src="../../codemirror/codemirror.js"></script>
    <script src="../../codemirror/xml.js"></script>
    <script src="../../codemirror/javascript.js"></script>
    <script src="../../codemirror/css.js"></script>
    <script src="../../codemirror/htmlmixed.js"></script>
    <script src="../../codemirror/foldcode.js"></script>
    <script src="../../LiveEditor.js"></script>
    <script src="../../jslint.min.js"></script>
    <script src="template.js"></script>
    <script type="text/javascript">
        window.addEventListener("DOMContentLoaded", function() {
            window.liveEditor = new HTMLiveCode();
            window.liveEditor.init();
        });
    </script>
</head>
<body>
<article>

</article>
</body>
</html>
```

It is important to provide a corresponding template.js file for this. This file holds the content of the live editor when loaded.

```
var HTMLiveCodeTemplate = '<!DOCTYPE html>\n\
<html>\n\
	<head>\n\
		<meta charset="utf-8" \/>\n\
		<title>HTMLiveCode<\/title>\n\
		<style type="text\/css">\n\
			\n\
		<\/style>\n\
		<script>\n\
		    \alert("Hello World");\n\
		<\/script>\n\
	<\/head>\n\n\
	<body>\n\
		\n\
	<\/body>\n\
<\/html>';
```
