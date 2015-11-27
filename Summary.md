<p>Sinlin – SVG preprocessor, that can add data from .ods files (<a class="tc-tiddlylink tc-tiddlylink-missing" href="#LibreOffice">LibreOffice</a> Calc) to SVG.</p><p>If input SVG file has tag with attribute &quot;$some_text&quot; and input .ods file has diapason named &quot;some_text&quot; (with n cells),
in output file this tag will be copied n times with corresponding value of its attribute.
If attribute has no &quot;$&quot;, then tag with one is only copied.</p><p>Example (there and in future input and output is divided by &quot;|&quot;):</p><p>Diapason <em>x</em> in .ods file:</p><pre><code>[1, 2, 3, 4, 5]</code></pre><p>Source | Out:</p><pre><code>&lt;svg&gt;					|&lt;svg&gt;
	&lt;g attr=&quot;$x&quot;&gt;			|	&lt;g attr=&quot;1&quot;&gt;&lt;/g&gt;
&lt;/svg&gt;					|	&lt;g attr=&quot;2&quot;&gt;&lt;/g&gt;
					|	&lt;g attr=&quot;3&quot;&gt;&lt;/g&gt;
					|	&lt;g attr=&quot;4&quot;&gt;&lt;/g&gt;
					|	&lt;g attr=&quot;5&quot;&gt;&lt;/g&gt;
					|&lt;/svg&gt;</code></pre><p>Other functions (that not need .ods data):</p><ul><li>&quot;$x, y, z&quot; - <a class="tc-tiddlylink tc-tiddlylink-resolves" href="#Array">Array</a> with values <em>x, y, z</em>;</li><li>&quot;$x; y; z&quot; - <a class="tc-tiddlylink tc-tiddlylink-resolves" href="#Arithmetic_Progression">Arithmetic_Progression</a> with initial term <em>x</em>, common difference <em>y</em> and limit <em>z</em>;</li><li>&quot;$[x]*3+2&quot; - <a class="tc-tiddlylink tc-tiddlylink-resolves" href="#Expression">Expression</a>.</li></ul>