<p>Simple text, diapason name, array, progression or expression may be used or in attribute alongside:</p><p>(there x is name of diapason [11, 12, 13, 14])</p><pre><code>&quot;text&quot;
________________________________________
text</code></pre><pre><code>&quot;$x&quot;
________________________________________
[11, 12, 13, 14]</code></pre><pre><code>&quot;$1, 2, 3, 4&quot;
________________________________________
[1, 2, 3, 4]</code></pre><pre><code>&quot;$5;1;9&quot;
________________________________________
[5, 6, 7, 8]</code></pre><pre><code>&quot;$2*3&quot;
________________________________________
[6]</code></pre><p>or with each other</p><pre><code>&quot;text$x&quot;
________________________________________
[text11, text12, text13, text14]</code></pre><pre><code>&quot;text$1, 2, 3, 4&quot;
________________________________________
[text1, text2, text3, text4]</code></pre><pre><code>&quot;text$5;1;9&quot;
________________________________________
[text5, text6, text7, text8]</code></pre><pre><code>&quot;text$2*3&quot;
________________________________________
[text6]</code></pre><pre><code>&quot;x$$1, 2, 3, 4&quot;
________________________________________
[111, 122, 133, 144]</code></pre><pre><code>&quot;$x$$5;1;9&quot;
________________________________________
[115, 126, 137, 148]</code></pre><pre><code>&quot;$text$2*3&quot;
________________________________________
[text6, text6, text6, text6]</code></pre><pre><code>&quot;$1, 2, 3, 4$$5;1;9&quot;
________________________________________
[15, 26, 37, 48]</code></pre><pre><code>&quot;$1, 2, 3, 4$$2*3&quot;
________________________________________
[16, 26, 36, 46]</code></pre><pre><code>&quot;$5;1;9$$2*3&quot;
________________________________________
[56, 66, 76, 86]</code></pre><p>or within expression (but expression in expression is not allowed). In that case text  must return only numbers.</p><pre><code>&quot;$2*3&quot;
________________________________________
[6]</code></pre><pre><code>&quot;$[x]*3&quot;
________________________________________
[33, 36, 39, 42]</code></pre><pre><code>&quot;$[1, 2, 3, 4]*3&quot;
________________________________________
[3, 6, 9, 12]</code></pre><pre><code>&quot;$[5;1;9]*3&quot;
________________________________________
[15, 18, 21, 24]</code></pre>