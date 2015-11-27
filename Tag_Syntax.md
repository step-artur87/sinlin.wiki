<p>If tag not consists text for preprocessor then it tag simply copied</p><pre><code>&lt;svg&gt;                                   |&lt;svg&gt;
&lt;g attr=&quot;text&quot;/&gt;                        |&lt;g attr=&quot;text&quot;/&gt;
&lt;/svg&gt;                                  |&lt;/svg&gt;</code></pre><p>If tag consists text for preprocessor in only one attribute on in tag's text, then one is copied once for one value from that text</p><pre><code>&lt;svg&gt;                                   |&lt;svg&gt;
&lt;g attr=&quot;$1, 2, 3, 4&quot;/&gt;                 |&lt;g attr=&quot;1&quot;/&gt;
&lt;s/vg&gt;                                  |&lt;g attr=&quot;2&quot;/&gt;
                                        |&lt;g attr=&quot;3&quot;/&gt;
                                        |&lt;g attr=&quot;4&quot;/&gt;
                                        |&lt;/svg&gt;
</code></pre><p>If text for preprocessor is in more than one attribute or in attributes or text, than all this texts must have the same quantity of values (except texts with one value)</p><pre><code>&lt;svg&gt;                                   |&lt;svg&gt;
&lt;g attr=&quot;$1, 2, 3, 4&quot;                   |&lt;g attr=&quot;1&quot; attr1=&quot;2&quot;/&gt;
attr1=&quot;$2, 4, 6, 8&quot;/&gt;                   |&lt;g attr=&quot;2&quot; attr1=&quot;4&quot;/&gt;
&lt;svg&gt;                                   |&lt;g attr=&quot;3&quot; attr1=&quot;6&quot;/&gt;
                                        |&lt;g attr=&quot;4&quot; attr1=&quot;8&quot;/&gt;
                                        |&lt;/svg&gt;</code></pre><pre><code>&lt;svg&gt;                                   |&lt;svg&gt;
&lt;g attr=&quot;$1, 2, 3, 4&quot;&gt;                  |&lt;g attr=&quot;1&quot;&gt;2&lt;/g&gt;
$2, 4, 6, 8                             |&lt;g attr=&quot;2&quot;&gt;4&lt;/g&gt;
&lt;/g&gt;                                    |&lt;g attr=&quot;3&quot;&gt;6&lt;/g&gt;
&lt;svg&gt;                                   |&lt;g attr=&quot;4&quot;&gt;8&lt;/g&gt;
                                        |&lt;/svg&gt;</code></pre><pre><code>&lt;svg&gt;                                   |&lt;svg&gt;
&lt;g attr=&quot;$1, 2, 3, 4&quot;                   |&lt;g attr=&quot;1&quot; attr1=&quot;2&quot; attr2=&quot;0&quot;/&gt;
attr1=&quot;$2, 4, 6, 8&quot;                     |&lt;g attr=&quot;2&quot; attr1=&quot;4&quot; attr2=&quot;0&quot;/&gt;
attr2=&quot;0&quot;/&gt;                             |&lt;g attr=&quot;3&quot; attr1=&quot;6&quot; attr2=&quot;0&quot;/&gt;
&lt;/svg&gt;                                  |&lt;g attr=&quot;4&quot; attr1=&quot;8&quot; attr2=&quot;0&quot;/&gt;
                                        |&lt;/svg&gt;</code></pre><pre><code>&lt;svg&gt;                                   |Error:
&lt;g attr=&quot;$1, 2, 3, 4&quot;                   |In tag &quot;g&quot; attributes have not same sizes:
attr1=&quot;$2, 4, 6&quot;/&gt;                      |attr(4)
&lt;/svg&gt;                                  |attr1(3)</code></pre><p>If tag and its child tag  consists text for preprocessor, then each copy this tag will consist each copy of its child tag.</p><pre><code>&lt;svg&gt;                                   |&lt;svg&gt;
&lt;g attr=&quot;$1, 2, 3, 4&quot;&gt;                  |&lt;g attr=&quot;1&quot;&gt;
&lt;g attr=&quot;$x, y&quot;/&gt;                       |&lt;g attr=&quot;x&quot;&gt;&lt;/g&gt;
&lt;/g&gt;                                    |&lt;g attr=&quot;y&quot;&gt;&lt;/g&gt;
&lt;/svg&gt;                                  |&lt;/g&gt;
                                        |&lt;g attr=&quot;2&quot;&gt;
                                        |&lt;g attr=&quot;x&quot;&gt;&lt;/g&gt;
                                        |&lt;g attr=&quot;y&quot;&gt;&lt;/g&gt;
                                        |&lt;/g&gt;
                                        |&lt;g attr=&quot;3&quot;&gt;
                                        |&lt;g attr=&quot;x&quot;&gt;&lt;/g&gt;
                                        |&lt;g attr=&quot;y&quot;&gt;&lt;/g&gt;
                                        |&lt;/g&gt;
                                        |&lt;g attr=&quot;4&quot;&gt;
                                        |&lt;g attr=&quot;x&quot;&gt;&lt;/g&gt;
                                        |&lt;g attr=&quot;y&quot;&gt;&lt;/g&gt;
                                        |&lt;/g&gt;
                                        |&lt;/svg&gt;

</code></pre>