Welcome to the Malicious-Code-Scanner wiki!

I had this nice piece of code in some malicious php file.  You can see they can create Base 64 with lots of combinations of maths here.

<?php $g___g_='base'.(32*2).'_de'.'code';$g___g_=$g___g_(str_replace(

Im not sure if this scanner picks it up.  I ran a scan and it did not find it.  I found this one by grepping for gzinflate.