The following table gives the correspondence of function names between Skov and other languages.

<table>
<tr><th> Skov </th><th> Factor </th><th> Racket </th><th> Clojure </th><th> Haskell </th><th> Python </th><th> Julia </th></tr>
<tr><td> true </td><td> t </td><td>  </td><td>  </td><td>  </td><td> True </td><td>  </td></tr>
<tr><td> false </td><td> f </td><td>  </td><td>  </td><td>  </td><td> False </td><td>  </td></tr>
<tr><td> add </td><td> + </td><td> + </td><td> + </td><td> + </td><td> + </td><td> + </td></tr>
<tr><td> sub </td><td> - </td><td> - </td><td> - </td><td> - </td><td> - </td><td> - </td></tr>
<tr><td> mul </td><td> * </td><td> * </td><td> * </td><td> * </td><td> * </td><td> * </td></tr>
<tr><td> div </td><td> / </td><td> / </td><td> / </td><td> / </td><td> / </td><td> / </td></tr>
<tr><td> map </td><td> map </td><td>  </td><td>  </td><td> map </td><td> map </td><td>  </td></tr>
<tr><td> filter </td><td>  </td><td>  </td><td>  </td><td> filter </td><td> filter </td><td>  </td></tr>
<tr><td> reduce </td><td>  </td><td>  </td><td>  </td><td> foldl </td><td> reduce </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> foldr </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> foldl1 </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> foldr1 </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> scanl </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> scanr </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> scanl1 </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> scanr1 </td><td>  </td><td>  </td></tr>
<tr><td> accumulate </td><td> accumulate </td><td>  </td><td>  </td><td>  </td><td>  </td><td>  </td></tr>
<tr><td> accumulate* </td><td> accumulate* </td><td>  </td><td>  </td><td>  </td><td>  </td><td>  </td></tr>
<tr><td> neg </td><td> neg </td><td>  </td><td>  </td><td> negate </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> head </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> tail </td><td>  </td><td>  </td></tr>
<tr><td> 2 map </td><td> 2map </td><td>  </td><td>  </td><td> zipWith </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> intersperse </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> intercalate </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> transpose </td><td>  </td><td>  </td></tr>
<tr><td> concat </td><td> concat </td><td>  </td><td>  </td><td> concat </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> iterate </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> takeWhile </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> dropWhile </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> span </td><td>  </td><td>  </td></tr>
<tr><td> natural sort </td><td> natural-sort </td><td>  </td><td>  </td><td> sort </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> group </td><td>  </td><td>  </td></tr>
</table>