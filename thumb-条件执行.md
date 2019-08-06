# IT
参考：  
`http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0489c/Cjabicci.html`  
`http://cration.rcstech.org/embedded/2014/03/02/arm-conditional-execution/`  
eg:  
当条件“EQ”符合时，执行指令1、3、4的mov操作，否则执行指令2的mov操作  
    `ITETT   EQ`  
    `MOVEQ   R0, #1  ;//指令1`  
    `MOVNE   R0, #0  ;//指令2`  
    `MOVEQ   R1, #0  ;//指令3`  
    `MOVEQ   R2, #0  ;//指令4`  
EQ -> 指令1  
E  -> 指令2  
T  -> 指令3  
T  -> 指令4