<p>(There x is name of diapason [11, 12, 13, 14] and y is name of diapason [15, 16, 17, 18]).
Expression can contain or only numbers</p><pre><code>&quot;$2*3&quot;
________________________________________
[6]</code></pre><p>nor diapason names, arrays or progressions (within &quot;[]&quot;)</p><pre><code>&quot;$[x]*3&quot;
________________________________________
[33, 36, 39, 42]</code></pre><pre><code>&quot;$[1, 2, 3, 4]*3&quot;
________________________________________
[3, 6, 9, 12]</code></pre><pre><code>&quot;$[5;1;9]*3&quot;
________________________________________
[15, 18, 21, 24]</code></pre><p>Also it can contain more than one diapason names, arrays or progressions</p><pre><code>&quot;$[x]*3+[y]*2&quot;
________________________________________
[63, 68, 73, 78]</code></pre><pre><code>&quot;$[1, 2, 3, 4]*3+[5;1;9]*2&quot;
________________________________________
[13, 18, 23, 28]</code></pre><p>In this case all this texts must have the same quantity of values (except texts with one value)</p><pre><code>&quot;$[1, 2, 3, 4]*3+[2, 4, 6, 8]*2&quot;
________________________________________
[7, 14, 21, 28]</code></pre><pre><code>&quot;$[1, 2, 3, 4]*3+[2, 4]*3&quot;
________________________________________
Error:
In tag &quot;g&quot; attributes have not same sizes:
1, 2, 3, 4 (4)
2, 4 (2)</code></pre><p>For evaluating expression this program used library
exp4j (see <a class="tc-tiddlylink-external" href="http://www.objecthunter.net/exp4j/" target="_blank">http://www.objecthunter.net/exp4j/</a>) and therefore next features available:</p><ul><li>Built-in operators<ul><li>Addition: 2 + 2</li><li>Subtraction: 2 - 2</li><li>Multiplication: 2 * 2</li><li>Division: 2 / 2</li><li>Exponentation: 2 ^ 2</li><li>Unary Minus,Plus (Sign Operators): +2 - (-2)</li><li>Modulo: 2 % 2</li></ul></li><li>Built-in functions<ul><li>abs: absolute value</li><li>acos: arc cosine</li><li>asin: arc sine</li><li>atan: arc tangent</li><li>cbrt: cubic root</li><li>ceil: nearest upper integer</li><li>cos: cosine</li><li>cosh: hyperbolic cosine</li><li>exp: euler's number raised to the power (e^x)</li><li>floor: nearest lower integer</li><li>log: logarithmus naturalis (base e)</li><li>log10: logarithm (base 10)</li><li>log2: logarithm (base 2)</li><li>sin: sine</li><li>sinh: hyperbolic sine</li><li>sqrt: square root</li><li>tan: tangent</li><li>tanh: hyperbolic tangent</li></ul></li><li>Scientific_notation <a class="tc-tiddlylink-external" href="see https://en.wikipedia.org/wiki/Scientific_notation" target="_blank">see https://en.wikipedia.org/wiki/Scientific_notation</a> (be aware that 'e/E' is no operator but part of a number and therefore an expression like 1.1e-([x]*2) can not be evaluated)</li><li>Implicit multiplication: 2sin(2[x][y][z]) is the same, as 2*sin(2*[x]*[y]*[z])</li></ul><p>See <a class="tc-tiddlylink tc-tiddlylink-resolves" href="https://github.com/step-artur87/sinlin/wiki/Using_syntax_constructions_together">Using_syntax_constructions_together</a>.
</p>