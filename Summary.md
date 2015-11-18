<p>Sinlin – SVG preprocessor, that can add data from .ods files (<a class="tc-tiddlylink tc-tiddlylink-missing" href="#LibreOffice">LibreOffice</a> Calc) to SVG.</p><p>If input SVG file has tag with attribute &quot;$some_text&quot; and input .ods file has diapason named &quot;some_text&quot; (with n cells),
in output file this tag will be copied n times with corresponding value of its attribute.</p><p>Example (there and in future source file text and out text is divided by &quot;|&quot;):
Diapason x in .ods file:</p><pre><code>[1, 2, 3, 4, 5]</code></pre><p>Source | Out:</p><pre><code>&lt;svg&gt;			|&lt;svg&gt;
	&lt;g attr=&quot;$x&quot;&gt;	|	&lt;g attr=&quot;1&quot;&gt;&lt;/g&gt;
&lt;/svg&gt;			|	&lt;g attr=&quot;2&quot;&gt;&lt;/g&gt;
			|	&lt;g attr=&quot;3&quot;&gt;&lt;/g&gt;
			|	&lt;g attr=&quot;4&quot;&gt;&lt;/g&gt;
			|&lt;/svg&gt;</code></pre><p>Other functions (that not need .ods data):</p><ul><li>&quot;$x, y, z&quot; - <a class="tc-tiddlylink tc-tiddlylink-resolves" href="#Array">Array</a> with values x, y, z;</li><li>&quot;$x; y; z&quot; - <a class="tc-tiddlylink tc-tiddlylink-resolves" href="#Arithmetic%20Progression">Arithmetic Progression</a> with initial term x, common difference y and limit z;</li><li>&quot;$[x]*3+2&quot; - <a class="tc-tiddlylink tc-tiddlylink-resolves" href="#Expression">Expression</a>.</li></ul>