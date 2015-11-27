<p>Three numbers, divided by &quot;;&quot; is arithmetic progression. First number is initial term, second number is common difference and all element of the progression is less then third number (or more if common difference is below zero) (spaces is ignored)</p><pre><code>&quot;$1;1;10&quot;
________________________________________
[1, 2, 3, 4, 5, 6, 7, 8, 9]</code></pre><pre><code>&quot;$1;0.1;2&quot;
________________________________________
[1, 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8, 1.9]</code></pre><pre><code>&quot;$10;-1;1&quot;
________________________________________
[10, 9, 8, 7, 6, 5, 4, 3, 2]</code></pre><pre><code>&quot;$-5;2;5&quot;
________________________________________
[-5, -3, -1, 1, 3]</code></pre><p>If there is only two number, that initial term became zero (its default value) and first number is common difference and all element of the progression is less then second number</p><pre><code>&quot;$1;10&quot;
________________________________________
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]</code></pre><p>If there is only one number, that initial term became zero (its default value), common difference became one (its default value) and all element of the progression is less then this number</p><pre><code>&quot;$;10&quot;
________________________________________
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]</code></pre><p>In other words, if <em>x</em> is initial term, <em>y</em> is common difference and <em>z</em> is max value limit, then arithmetic progression can be defined in these formats</p><table><tbody><tr class="evenRow"><td>Format</td><td>Default values</td></tr><tr class="oddRow"><td>&quot;$x; y; z&quot;</td><td align="center">–</td></tr><tr class="evenRow"><td>&quot;$y; z&quot;</td><td align="center">x=0</td></tr><tr class="oddRow"><td>&quot;$z&quot;</td><td align="center">x=0, y=1</td></tr></tbody></table><p>See <a class="tc-tiddlylink tc-tiddlylink-resolves" href="https://github.com/step-artur87/sinlin/wiki/Using_syntax_constructions_together">Using_syntax_constructions_together</a>.
</p>