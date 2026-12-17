# jnr-jenner-analytics-compute-the-three-stocks-with-best-and-worst-mean-compound-growth-rates
Jenner Analytics compute the three stocks with best and worst mean compound growth rates
    /*---
    c:/utl/jnr-jenner-analytics-compute-the-three-stocks-with-best-and-worst-mean-compound-growth-rates.sas
    ---*/
    
    Original Solution in a post on SAS-L by
    ted.j.conway@GMAIL.COM
    https://listserv.uga.edu/scripts/wa-UGA.exe?A2=SAS-L;40256d61.2612A&S=
 
    Jenner Analytics compute the three stocks with best and worst mean compound growth rates

    Example of integrating SQL with Jenner macro language

    Too long to post see
    https://tinyurl.com/mfjfaf65
    https://github.com/rogerjdeangelis/jnr-jenner-analytics-compute-the-three-stocks-with-best-and-worst-mean-compound-growth-rates

    HERE IS WHAT I WANT

    Best Performing
    STOCKS1=AMZ  STOCKS2=AAP  STOCKS3=TEX
    RETURNS1=1.1 RETURNS2=1.09 RETURNS3=1.09
    Compound Rate
    Geometric Mean = 1.0949885844

    Manual check
    compound growth = (1.10*1.09*1.09)**(1/3) = 1.0949885844

    CONTENTS
      1. INPUT
      2. PROCESS
      3. OUTPUT
      4. LOG

    *  1. INPUT ;
    *  -------- ;
    data workx.stock_growth;
       input stock$ return 5.2 @@;
    cards4;
    AAP 1.09 MSF 1.01 NVD 1.02 GOG 1.08 AMZ 1.10 TSL 1.07
    KOA 1.06 JPM 1.05 IBM 1.06 MBI 1.03 TEX 1.09 WMT 1.04
    ;;;;
    run;
    /*---
     Obs  STOCK  RETURN
      1    AAP     1.09
      2    MSF     1.01
      3    NVD     1.02
           ...
     12    WMT     1.04
    ---*/

    *  2. PROCESS ;
    *  ---------- ;
    %macro stocks(ord3)/
      des="For best 3 stocks use ord3=desc, for worst use asc";
    proc sql nowarn;
    reset outobs=3 ;
    select
       stock
      ,return
    into
      :stocks1-
     ,:returns1-
    from
       workx.stock_growth
    order
       by return &ord3
    ;quit;

    %put %sysfunc(ifc(&ord3=desc,Best,Worst)) Performing;
    %put &=stocks1  &=stocks2  &=stocks3;
    %put &=returns1 &=returns2 &=returns3;
    %put Compound Rate;
    %put Geometric Mean = %sysfunc(geomean(&returns1,returns2,&returns3));

    %mend stocks;

    %stocks(desc);
    %stocks(asc);

    *  2. OUTPUT ;
    *  ---------- ;

     Best Performing
     STOCKS1=AMZ  STOCKS2=AAP  STOCKS3=TEX
     RETURNS1=1.1 RETURNS2=1.09 RETURNS3=1.09
     Compound Rate
     Geometric Mean = 1.0949885844

     Worst Performing
     STOCKS1=MSF  STOCKS2=NVD  STOCKS3=MBI
     RETURNS1=1.01 RETURNS2=1.02 RETURNS3=1.03
     Compound Rate
     Geometric Mean = 1.0199509792

    *  2. LOG ;
    *  ---------- ;

    NOTE: Copyright (c) 2026 Jenner Analytics Ltd., London, England.
    NOTE: Jenner v1.5.138 (build v1.5.138+f8668602ab.20261209T111222Z)
          Licensed to Roger DeAngelis, Serial 3BF7B3E6.
    NOTE: Option VALIDVARNAME changed to UPCASE.
    NOTE: Option FORMCHAR changed to |----|+|---+=|-/\<>*.
    autoexec started  16DEC2026:10:35:21

    NOTE: DATA statement used (Total process time):
          real time           0.03 seconds
          cpu time            0.04 seconds


    NOTE: Library WORKX assigned path=d:/wpswrkx.
    NOTE: Library LIBRARY assigned path=d:/wpswrkx.

    NOTE: The data set WORKX.CLASS has 19 observations and 5 variables.
    NOTE: DATA statement used (Total process time):
          real time           0.02 seconds
          cpu time            0.03 seconds


    LOG:  16DEC2026:10:35:21

    NOTE: DATA statement used (Total process time):
          real time           0.03 seconds
          cpu time            0.03 seconds


    NOTE: Option SASAUTOS changed to c:/otojnr.
    autoexec completed  16DEC2026:10:35:21

    NOTE: DATA statement used (Total process time):
          real time           0.02 seconds
          cpu time            0.03 seconds


    1
    2          %macro stocks(ord3)/
    3            des="For best 3 stocks use ord3=desc, for worst use asc";
    4          proc sql nowarn;
    5          reset outobs=3 ;
    6          select
    7             stock
    8            ,return
    9          into
    10           :stocks1-
    11          ,:returns1-
    12         from
    13            workx.stock_interest
    14         order
    15            by return &ord3
    16         ;quit;
    17
    18         %put %sysfunc(ifc(&ord3=desc,Best,Worst)) Performing;
    19         %put &=stocks1  &=stocks2  &=stocks3;
    20         %put &=returns1 &=returns2 &=returns3;
    21         %put Compound Rate;
    22         %put Geometric Mean = %sysfunc(geomean(&returns1,returns2,&returns3));
    23
    24         %mend stocks;
    25
    26         %stocks(desc);
    NOTE: PROCEDURE SQL used (Total process time):
          real time           0.03 seconds
          cpu time            0.04 seconds


    Best Performing
    STOCKS1=AMZ  STOCKS2=AAP  STOCKS3=TEX
    RETURNS1=1.1 RETURNS2=1.09 RETURNS3=1.09
    Compound Rate
    Geometric Mean = 1.0949885844
    27         %stocks(asc);
    NOTE: PROCEDURE SQL used (Total process time):
          real time           0.01 seconds
          cpu time            0.01 seconds


    Worst Performing
    STOCKS1=MSF  STOCKS2=NVD  STOCKS3=MBI
    RETURNS1=1.01 RETURNS2=1.02 RETURNS3=1.03
    Compound Rate
    Geometric Mean = 1.0199509792

    * END ;
