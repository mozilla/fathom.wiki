It's still very early, and nothing is finalized yet, but this is to give you an idea how to accomplish things by declaring rules and associated verbs.

```javascript
var bodyTextExtractorRules = [
    // Score by length of directly contained text:
    rule(dom('p,div'), paragraphish),

    // Give bonus for being in a semantically appropriate tag:
    rule(typed('paragraphish'), node => node.el.tagName == 'p' ? 1.5 : 1),

    // Scale by inverse of link density:
    rule(typed('paragraphish'), node.linkDensity),

    // Favor clumps of paragraphish things:
    rule(typed('paragraphish'), node => node.numSiblingsOfAtLeastOfScore(200) * 1.5)
];
var facts = rank(someDomTree, bodyTextExtractorRules);


var titleExtractorRules = [
    // Score <title> tag the lowest, since it's often full of site names and
    // such:
    rule(dom('title'), titleish(2)),

    // Score these other things progressively higher. The numbers act as
    // multipliers against an initial, assumed score of 1.
    rule(dom('meta[name=hdl]'), titleish(3)),
    rule(dom('meta[property="twitter:title"]'), titleish(4)),
    rule(dom('meta[property="og:title"]'), titleish(5))
];
var facts = rank(someDomTree, titleExtractorRules);
var title = maxScore('titleish');



function titleish(score) {
    function ranker(node) {
        return {
            type: 'titleish',
            score: score
        }
    }
}


// Score a DOM node based on how much it resembles a maximally tight block
// element full of text.
function paragraphish(node) {
    return {
        type: 'paragraphish',
        score: sum(map(inlineTexts(node),
                       str => collapseWhitespace.length))
    }
}
```