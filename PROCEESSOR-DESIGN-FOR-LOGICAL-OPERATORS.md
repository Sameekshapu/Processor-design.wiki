

![logical_op drawio](https://github.com/Sameekshapu/Processor-design/assets/109358747/3c85a6ef-affa-4863-85c4-52b12f9e20c2)



i instruction take an immediate as the second operand immediates are 12 bit long sign extended.


## AND OPERATION

and u0, u1, u2

immediate value

andi u0,u1, 0x5CC
 
The 12 bit immediate in ANDI is sign extended

                 u1          0000 0000 0000 0000 0011 0100 0101 0111

                 t2 or immd    0000 0000 0000 0000 0000 0101 1100 1100

                 u0           0000 0000 0000 0000 0000 0100 0100 0100


## OR OPERATION 

or k0, k1, k2 

ori k0, k1, 0xFFFFFDC0

The 12-bit immediate is sign extended


                         k1            10000 0100 0000 0000 0101 0010 0101 1010

                         k2 or immd    1111 1111 1111 1111 1111 1101 1100 0000

                         k0            1111 1111 1111 1111 1111 1111 1101 1010

## XOR OPERATION


                         xor          t0, t1, t2 

                         xori         t0, t1, 0x5CF


The 12-bit immediate is sign extended


                            t1            0101 1110 1111 1111 1100 1100 1001 1110

                            t2 or immd    0000 0000 0000 0000 0000 0101 1100 1111

                            t0            0101 1110 1111 1111 1100 1001 0101 0001

                            xori  t0, t1, -1


The 12-bit immediate is sign extended

                               t1             0101 1110 1111 1111 1100 1100 1001 1110 

                               immd           1111 1111 1111 1111 1111 1111 1111 1111
                               
                               t0             0000 1111 1111 1111 1100 0011 1111 1111
             

Invert bits in a word (32 bits) 

Change 0 to 1, and 1 to 0 

RISC V does not have NOT, NOT is done with an XOR

    NOTE: NOT is a Pseudoinstruction

   not t0, t1  # xori t0, t1, -1


                                   t1             1111 0000 0000 0000 0011 1100 0000 0000

                                   immd           1111 1111 1111 1111 1111 1111 1111 1111

                                   t0             0000 1111 1111 1111 1100 0011 1111 1111



