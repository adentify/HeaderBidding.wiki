# Welcome to the HeaderBidding wiki!



## Rubicon:
- Rubcion makes single request per ad-size even for the same slot so if we want to check our Banner & MPU slots we'd need to do 4 auctions (728x90, 970x250 and 300x250, 300x600)
- When you have multiple sizes eg; [2,57] and you have multiple slots (ban & mpu) then prebid will check the first size from the first adunit and then the first size from the 2nd adunit then the 2nd size from the 1st unit and then the 2nd size from the 2nd unit.

### AdTag to be used:
Obtained from this: https://github.com/rubicon-project/FastLane/blob/master/IntegrationExamples/creative_render.html

```
<!-- RPFL [w]x[h] Creative -->
<script  type='text/javascript'>
 var ifm = document.scripts[document.scripts.length-1].parentNode;
 var rptag = window.parent.rubicontag || window.top.rubicontag; 
 // replace <size­id> with the corresponding Rubicon Project Size ID
 fltag.renderCreative(ifm, '%%PATTERN:rpfl_elemid%%', '<size­id>'); 
</script>
```