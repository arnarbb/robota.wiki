dekk = 4 inches = 101mm 
u = 101 * PI = 317,3cm
fjöldi snúningar = 500/317,4 = 1,56 snúnningar

BASELENGTH = 1,56 * 360 = 562

gera while loopu í staðin:

while( encoder<562){
motor[Leftmotor]  = 127;
motor[Rightmotor] = 127;

}

motor[right]=0;
motor[left]=0;