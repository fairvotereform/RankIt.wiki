## Background
Nationbuilder (and some other content management systems) doesn't accept iframes, which are required for Rankit.vote to be embedded on fairvote.org. This prevents us from being able to put polls on Fairvote.org in a responsive way.

## Instructions for putting polls on Fairvote
1. First, copy the ID of the poll. You can find it as the long string. For example, in `https://rankit.vote/vote/y644FmoM7b1T8lmAWAP4/success` the ID is `y644FmoM7b1T8lmAWAP4`.

2. For the code below, replace `ndaYgvDrHGsypjbjBROy` with the ID of the poll you wish to embed.

```
<p><code class="generate generate-iframe"><span class="src">https://rankit-vote.appspot.com/vote/ndaYgvDrHGsypjbjBROy</span><span class="style">border:1px solid #f1f1f1;</span><span class="height">550px</span><span class="width">350px</span><span class="scrolling">yes</span><span class="frameborder">1</span><span class="marginheight">0px</span><span class="marginwidth">0px</span></code></p>
```

3. Directly paste the code into Nationbuilder. You **do not** need to run this through the iframe creator.