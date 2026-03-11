# dev-algo
VARIABLES u, r:entier
DEBUT
  POUR (u<-0,r<-9,u<20)
    AFFICHER u*r
    SI (u*r%2=0) ALORS 
      AFFICHER "c'est un nombre pair"  
    FINSI
  FINPOUR
