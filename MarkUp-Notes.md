## First Iteration: What to mark-up
example poem structure
```
<div type="poem" subtype="">
   <head>
      <title type="main"></title>
   </head>

   <lg type="stanza" subtype="quatrain/etc" n="">
      <l n=""></l>
   </lg>

</div>
```
With subtitle/dedication

```
<TEI>
<teiHeader></teiHeader>
<text>
<body>
<div type="poem" subtype="sonnet or other poem type">
     <head>
          <title type="main">TITLE OF THE POEM</title>
          <title type="sub">Use when there's a subtitle or dedication</title>
     </head>
     <lg type="stanza" subtype="quatrain/etc" n="">
          <l n=""></l>
     </lg>
</div>
</body>
</text>
</TEI>