<html>
<body>
<!--StartFragment--><h2 data-start="310" data-end="385">🏗️ STRUCTURE: <em data-start="328" data-end="385">Saris &amp; Stereotypes — Draping the Colonized Female Form</em></h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Layer | Component | Description | Data Type | Symbolic Function
-- | -- | -- | -- | --
1. Dataset | Cultural_Imagery_Archive | Collection of visual and textual data from advertisements, films, and social feeds depicting women in “traditional attire.” | TABLE | Acts as the loom where gender, fashion, and power intertwine
2. Identity Fields | gender, attire_type, cultural_context, era | Encodes the sociocultural and temporal framing of the female body | STRING | Distinguishes between self-expression and imposed identity
3. Representation Metrics | modesty_score, eroticization_index, agency_coefficient | Quantifies how the sari is both revered and restraining | FLOAT | Captures paradox between respectability and repression
4. Gaze Variables | camera_angle, narrative_voice, viewer_response | Measures how perspective enforces or subverts objectification | FLOAT / STRING | Maps the choreography of the colonial gaze
5. Output Variables | Cultural_Control_Index, Sensual_Subjugation_Ratio, Visibility_Type | Derived indicators of how tradition and desire mask patriarchy | FLOAT / STRING | Diagnoses the sari as a colonial script disguised as sanctity
6. Meta Command | DRAPE('body', 'history'), UNDRESS('narrative') | Ritual prompts for revealing power beneath ornament | FUNCTION | Transforms critique into embodied awareness

</div></div>
<hr data-start="1870" data-end="1873">
<h2 data-start="1875" data-end="1909">💽 SQL THINGY: <em data-start="1893" data-end="1909">Big Data Query</em></h2>
<pre class="overflow-visible!" data-start="1911" data-end="3011"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-sql"><span><span><span class="hljs-keyword">SELECT</span></span><span>
    cia.image_id,
    cia.gender,
    cia.attire_type,
    cia.cultural_context </span><span><span class="hljs-keyword">AS</span></span><span> "Colonial_Frame",
    </span><span><span class="hljs-built_in">AVG</span></span><span>(cia.modesty_score) </span><span><span class="hljs-keyword">AS</span></span><span> "Perceived_Purity",
    </span><span><span class="hljs-built_in">AVG</span></span><span>(cia.eroticization_index) </span><span><span class="hljs-keyword">AS</span></span><span> "Eroticization_Level",
    </span><span><span class="hljs-built_in">AVG</span></span><span>(cia.agency_coefficient) </span><span><span class="hljs-keyword">AS</span></span><span> "Agency_Quotient",
    (</span><span><span class="hljs-built_in">AVG</span></span><span>(cia.eroticization_index) </span><span><span class="hljs-operator">/</span></span><span> </span><span><span class="hljs-built_in">NULLIF</span></span><span>(</span><span><span class="hljs-built_in">AVG</span></span><span>(cia.modesty_score),</span><span><span class="hljs-number">0</span></span><span>)) </span><span><span class="hljs-keyword">AS</span></span><span> "Sensual_Subjugation_Ratio",
    (</span><span><span class="hljs-number">1</span></span><span> </span><span><span class="hljs-operator">-</span></span><span> </span><span><span class="hljs-built_in">AVG</span></span><span>(cia.agency_coefficient)) </span><span><span class="hljs-keyword">AS</span></span><span> "Cultural_Control_Index",
    </span><span><span class="hljs-keyword">CASE</span></span><span>
        </span><span><span class="hljs-keyword">WHEN</span></span><span> </span><span><span class="hljs-built_in">AVG</span></span><span>(cia.eroticization_index) </span><span><span class="hljs-operator">&gt;</span></span><span> </span><span><span class="hljs-number">0.7</span></span><span> </span><span><span class="hljs-keyword">AND</span></span><span> </span><span><span class="hljs-built_in">AVG</span></span><span>(cia.modesty_score) </span><span><span class="hljs-operator">&gt;</span></span><span> </span><span><span class="hljs-number">0.7</span></span><span> </span><span><span class="hljs-keyword">THEN</span></span><span> </span><span><span class="hljs-string">'Decorated_Discipline'</span></span><span>
        </span><span><span class="hljs-keyword">WHEN</span></span><span> </span><span><span class="hljs-built_in">AVG</span></span><span>(cia.eroticization_index) </span><span><span class="hljs-operator">&gt;</span></span><span> </span><span><span class="hljs-number">0.7</span></span><span> </span><span><span class="hljs-keyword">AND</span></span><span> </span><span><span class="hljs-built_in">AVG</span></span><span>(cia.agency_coefficient) </span><span><span class="hljs-operator">&lt;</span></span><span> </span><span><span class="hljs-number">0.3</span></span><span> </span><span><span class="hljs-keyword">THEN</span></span><span> </span><span><span class="hljs-string">'Erotic_Containment'</span></span><span>
        </span><span><span class="hljs-keyword">ELSE</span></span><span> </span><span><span class="hljs-string">'Ambiguous_Adornment'</span></span><span>
    </span><span><span class="hljs-keyword">END</span></span><span> </span><span><span class="hljs-keyword">AS</span></span><span> "Visibility_Type"
</span><span><span class="hljs-keyword">FROM</span></span><span>
    Cultural_Imagery_Archive cia
</span><span><span class="hljs-keyword">WHERE</span></span><span>
    cia.gender </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-string">'female'</span></span><span>
    </span><span><span class="hljs-keyword">AND</span></span><span> cia.attire_type </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-string">'sari'</span></span><span>
    </span><span><span class="hljs-keyword">AND</span></span><span> cia.era </span><span><span class="hljs-keyword">IN</span></span><span> (</span><span><span class="hljs-string">'colonial'</span></span><span>, </span><span><span class="hljs-string">'postcolonial'</span></span><span>, </span><span><span class="hljs-string">'digital'</span></span><span>)
</span><span><span class="hljs-keyword">GROUP</span></span><span> </span><span><span class="hljs-keyword">BY</span></span><span>
    cia.image_id, cia.gender, cia.attire_type, cia.cultural_context
</span><span><span class="hljs-keyword">ORDER</span></span><span> </span><span><span class="hljs-keyword">BY</span></span><span>
    Cultural_Control_Index </span><span><span class="hljs-keyword">DESC</span></span><span>;

</span><span><span class="hljs-comment">-- 🧩 Meta Command:</span></span><span>
</span><span><span class="hljs-comment">-- DRAPE('body', 'history');</span></span><span>
</span><span><span class="hljs-comment">-- UNDRESS('narrative');</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3013" data-end="3016">
<h3 data-start="3018" data-end="3045">🧠 INTERPRETATION LAYER</h3>
<ul data-start="3047" data-end="3669">
<li data-start="3047" data-end="3137">
<p data-start="3049" data-end="3137"><strong data-start="3049" data-end="3067">Dataset Logic:</strong> The sari as both veil and vector — hiding freedom behind tradition.</p>
</li>
<li data-start="3138" data-end="3247">
<p data-start="3140" data-end="3247"><strong data-start="3140" data-end="3166">Modesty vs. Eroticism:</strong> The double bind of the colonized feminine — purity marketed, pleasure policed.</p>
</li>
<li data-start="3248" data-end="3360">
<p data-start="3250" data-end="3360"><strong data-start="3250" data-end="3277">Cultural_Control_Index:</strong> The closer to 1, the stronger the patriarchal or colonial hold on female agency.</p>
</li>
<li data-start="3361" data-end="3460">
<p data-start="3363" data-end="3460"><strong data-start="3363" data-end="3393">Sensual_Subjugation_Ratio:</strong> Shows how “respectable sensuality” is used to discipline desire.</p>
</li>
<li data-start="3461" data-end="3560">
<p data-start="3463" data-end="3560"><strong data-start="3463" data-end="3483">Visibility_Type:</strong> Categorizes how the sari performs — as sanctity, spectacle, or subversion.</p>
</li>
<li data-start="3561" data-end="3669">
<p data-start="3563" data-end="3669"><strong data-start="3563" data-end="3580">Meta Command:</strong> Urges the reader to rewrap history — to see fabric as narrative, and narrative as armor.</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>