You can download a somewhat old version of the current PostgreSQL database with some data stripped out for sanitization purposes. The dump is available at:

http://sonohara.donmai.us/dump/danbooru.sanitized.dump.aa
http://sonohara.donmai.us/dump/danbooru.sanitized.dump.ab

...

http://sonohara.donmai.us/dump/danbooru.sanitized.dump.ay

These files need to be concatenated together and the resulting file can be loaded into a database using pg_restore. The MD5 sums of the various files are:

| MD5 Hash                         | File                       |
|----------------------------------|----------------------------|
| 34a89adbe2634ed8e57b1122e7f2d2f3 | danbooru.sanitized.dump.aa | 
| d19329aaeda817a6538f83ed15674aae | danbooru.sanitized.dump.ab | 
| 8eb3160b325a0bab920df85b18fd8a05 | danbooru.sanitized.dump.ac | 
| 5645fb947dea9a5544c069697f189d32 | danbooru.sanitized.dump.ad | 
| d8cf6dcf497cd8d6339cb4679efbb457 | danbooru.sanitized.dump.ae | 
| 677497e6e22ccc96bb38abfe4ec80abf | danbooru.sanitized.dump.af | 
| d0d57a68524d85d7bf7d98cc573d4429 | danbooru.sanitized.dump.ag | 
| 117f4f3c8704c1f90b316d53f7173cbd | danbooru.sanitized.dump.ah | 
| 7688e620a2b6ffcf13a35a0283c05421 | danbooru.sanitized.dump.ai | 
| a2e4f67b95851e379e6e830a315aafd2 | danbooru.sanitized.dump.aj | 
| 4c84af2e162f5b9c9b7f9c77159cb03e | danbooru.sanitized.dump.ak | 
| 47691fdefa2897301ea275defd9bac94 | danbooru.sanitized.dump.al | 
| 7dc69bcee46bc2c4acdbd61dbde6bc8d | danbooru.sanitized.dump.am | 
| 2e7a44c8bd14870be543aecc06e64402 | danbooru.sanitized.dump.an | 
| 8af801885e0c526545cf39f9bd69c5e1 | danbooru.sanitized.dump.ao | 
| deae8da5b00e65377487aee7d4c04d95 | danbooru.sanitized.dump.ap | 
| b4d241dd260b6479f5611f56d19ff840 | danbooru.sanitized.dump.aq | 
| 185793b285585968de306d91dbc2ff76 | danbooru.sanitized.dump.ar | 
| 3e7ec22d3bb192253e3083e2a4662469 | danbooru.sanitized.dump.as | 
| 195071bff32583ffed5a52d5082a0458 | danbooru.sanitized.dump.at | 
| 2d5b30785ff79b03edd3dbce5b9b76ea | danbooru.sanitized.dump.au | 
| 0710b0516898df8a66d1b9a6e58388bf | danbooru.sanitized.dump.av | 
| ca24880019ecaec15a1b79fab71bf9c8 | danbooru.sanitized.dump.aw | 
| 7b643fe038a02ece4c4c67572f974fdd | danbooru.sanitized.dump.ax | 
| fb04deea3260a3ec9b9d26e608b1bb0a | danbooru.sanitized.dump.ay | 

