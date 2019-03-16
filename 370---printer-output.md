# 370 I/O  "Hello World" to printer

 r 00200= 4120 C046          # 02048     9          LA    R2,CCWPRINT
 r 00204= 5020 0048          #          10          ST    R2,CAW
 r 002016= 9C00 000E          #          11 DOIO     SIO   X'0E'
 r 00201A= 9D00 000E          #          12          TIO   X'0E'
   #
 r 00201E #                                                   BZ    CONTINUE
 r 002022 #                                                   BC    4,CSWSTORD
 #                                                   BC    2,RETRYIO
 #                                                   BC    1,NOTOP
 #
          