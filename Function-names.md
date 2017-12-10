The following table gives the correspondence of function names between Skov and other languages.

###  Booleans
<table>
<tr><th> Skov </th><th> Factor </th><th> Racket </th><th> Clojure </th><th> Haskell </th><th> Python </th><th> Ruby </th></tr>
<tr><td> true </td><td> t </td><td> #t </td><td>  </td><td> True </td><td> True </td><td> </td></tr>
<tr><td> false </td><td> f </td><td> #f </td><td>  </td><td> False </td><td> False </td><td> </td></tr>
<tr><td> and </td><td> and </td><td> and </td><td>  </td><td> && </td><td> and </td><td>  </td></tr>
<tr><td> or </td><td> or </td><td> or </td><td>  </td><td> || </td><td> or </td><td>  </td></tr>
<table>

###  Numbers
<tr><th> Skov </th><th> Factor </th><th> Racket </th><th> Clojure </th><th> Haskell </th><th> Python </th><th> Ruby </th></tr>
<tr><td> add </td><td> + </td><td> + </td><td> + </td><td> + </td><td> + </td><td> + </td></tr>
<tr><td> sub </td><td> - </td><td> - </td><td> - </td><td> - </td><td> - </td><td> - </td></tr>
<tr><td> mul </td><td> * </td><td> * </td><td> * </td><td> * </td><td> * </td><td> * </td></tr>
<tr><td> div </td><td> / </td><td> / </td><td> / </td><td> / </td><td> / </td><td> / </td></tr>
<tr><td> neg </td><td> neg </td><td>  </td><td>  </td><td> negate </td><td>  </td><td>  </td></tr>
<table>

###  Sequences
<tr><th> Skov </th><th> Factor </th><th> Racket </th><th> Clojure </th><th> Haskell </th><th> Python </th><th> Ruby </th></tr>
<tr><td> length </td><td> length </td><td>  </td><td>  </td><td>  </td><td> len </td><td>  </td></tr>
<tr><td> append </td><td> append </td><td>  </td><td>  </td><td> ++ </td><td>  </td><td>  </td></tr>
<tr><td> prefix </td><td> prefix </td><td>  </td><td>  </td><td>  </td><td>  </td><td>  </td></tr>
<tr><td> suffix </td><td> suffix </td><td>  </td><td>  </td><td>  </td><td> .append </td><td>  </td></tr>
<tr><td> map </td><td> map </td><td>  </td><td>  </td><td> map </td><td> map </td><td> map, collect </td></tr>
<tr><td> filter </td><td>  </td><td>  </td><td>  </td><td> filter </td><td> filter </td><td> filter, select </td></tr>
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
<tr><td> first </td><td> first </td><td>  </td><td>  </td><td> head </td><td>  </td><td>  </td></tr>
<tr><td> rest </td><td> rest </td><td>  </td><td>  </td><td> tail </td><td>  </td><td>  </td></tr>
<tr><td> zip </td><td> zip </td><td>  </td><td>  </td><td> zip </td><td>  </td><td>  </td></tr>
<tr><td> 2map </td><td> 2map </td><td>  </td><td>  </td><td> zipWith </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> intersperse </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> intercalate </td><td>  </td><td>  </td></tr>
<tr><td> flip </td><td> flip </td><td>  </td><td>  </td><td> transpose </td><td>  </td><td>  </td></tr>
<tr><td> concat </td><td> concat </td><td>  </td><td>  </td><td> concat </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> iterate </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> takeWhile </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> dropWhile </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> span </td><td>  </td><td>  </td></tr>
<tr><td> natural sort </td><td> natural-sort </td><td>  </td><td>  </td><td> sort </td><td>  </td><td>  </td></tr>
<tr><td>  </td><td>  </td><td>  </td><td>  </td><td> group </td><td>  </td><td>  </td></tr>
<tr><td> nth </td><td> nth </td><td>  </td><td>  </td><td> ! </td><td>  </td><td>  </td></tr>
<tr><td> split </td><td> split </td><td>  </td><td>  </td><td> split </td><td>  </td><td>  </td></tr>
</table>