# asciiCore/samples
Simple particle simulation in ascii art.  
GitHub: https://github.com/YujiSODE/asciiCore  
Wiki: https://github.com/YujiSODE/asciiCore/wiki  
>Copyright (c) 2018 Yuji SODE \<yuji.sode@gmail.com\>  
>This software is released under the MIT License.  
>See LICENSE or http://opensource.org/licenses/mit-license.php
______
# Sample codes
## test_asciiCore00.tcl

    source -encoding utf-8 ./asciiCore.tcl;
    ::asciiCore::resize 20 10;
    ::asciiCore::setEnvX wind -0.05;
    ::asciiCore::setEnvY gravity [expr {9.8*0.08}];
    #################
    ::asciiCore::setFree [::asciiCore::setIsolated [::asciiCore::setObject @ 1 {3 3} {0 0}]];
    ::asciiCore::setObject A 1 {6 3} {-1 0};
    ::asciiCore::setObject B 1 {10 0} {0 1};
    ::asciiCore::setObject C 1 {10 4} {0 -0.5};
    #################
    ::asciiCore::run 8 1000;
    parray ::asciiCore::idMap;
    ::asciiCore::output_JS {asciiCore_sample00};

## test_asciiCore01.tcl

    source -encoding utf-8 ./asciiCore.tcl;
    ::asciiCore::resize 20 10;
    ::asciiCore::setEnvY gravity [expr {9.8*0.08}];
    #################
    ::asciiCore::setObject A 1 {6 3};
    ::asciiCore::setObject B 1 {4 0};
    #################
    set i 0;
    while {$i<10} {
    	::asciiCore::setFree [::asciiCore::setIsolated [::asciiCore::setObject @ 10 [list $i 8]]];
    	incr i 1;
    };
    #################
    ::asciiCore::run 10 1000;
    parray ::asciiCore::idMap;
    ::asciiCore::output_JS {asciiCore_sample01};

## test_asciiCore02.tcl

    source -encoding utf-8 ./asciiCore.tcl;
    ::asciiCore::resize 20 10;
    #################
    ::asciiCore::setObject A 1 {6 3} {1 0};
    ::asciiCore::setObject B 1 {6 4} {1 0};
    ::asciiCore::setObject C 1 {6 5} {1 0};
    ::asciiCore::setObject D 1 {7 4} {1 0};
    #################
    set i 1;
    while {$i<9} {
    	::asciiCore::setObject @ 0.5 "10 $i";
    	incr i 1;
    };
    #################
    ::asciiCore::run 8 1000;
    parray ::asciiCore::idMap;
    ::asciiCore::output_JS {asciiCore_sample02};
