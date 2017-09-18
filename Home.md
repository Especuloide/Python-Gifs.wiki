import numpy as np
import pandas as pd
import matplotlib.animation as animation
from matplotlib import pyplot
from random import randint



fig, g = pyplot.subplots(figsize=(6,6)) 

z = "steelblue" 
pyplot.rcParams['axes.facecolor'] = z
pyplot.rcParams['savefig.facecolor'] = z


def square2(x,y,t,v,a,ar,c,q):
 
 q = -q
 cf = "white" # color
  
 a =  0.5 
  
 if c%2 != 0 :
   
    pyplot.axhspan(y-q,y-q+t,x,x+t, alpha = a/1, color = cf, ec = "black")
     
    
 else :
     
     cf = "orange"  
     pyplot.axhspan(y-q,y-q+t,x,x+t, alpha = a/1, color = cf, ec = "black")
     
 

 pyplot.grid(False)
 
 pyplot.yticks([])
 pyplot.xticks([])
 pyplot.ylim(1,0)
 pyplot.axis("OFF")
 #pyplot.xlim(-1,1)

 pyplot.show() 

 return



def square3(x,y,t,v,a,ar,c,q,e):
  
 cf = "white" # color
 a = 0.5 
 ar = 0.5 
 
 if c%2 != 0 :
    
     pyplot.axhspan(y,y+t,x,x+t, alpha = a/1, color = cf, ec = "black")
 
 else :
     
     cf = "orange"
     pyplot.axhspan(y,y+t,x,x+t, alpha = ar/1, color = cf, ec = "black") 
     
     

 pyplot.grid(False)
 
 pyplot.yticks([])
 pyplot.xticks([])
 pyplot.ylim(1,0)
 pyplot.axis("OFF")
 #pyplot.xlim(e,0)

 pyplot.show() 

 return



l = []
v = []

for n in range (0,240) : #Number of squares (240)
  m = 100
  a = float(randint(0,m))/100
  b = float(randint(0,m))/100
   
  t = 110 # Maximum size of the squares
  c = float(randint(20,t))/1000  
  
  
  q = float(randint(10,60))/9000 # sink rate
  
  l.append([a,b,c])
  v.append(q)
  
vdf = pd.DataFrame(v,columns =["sink"]) 



fr  = 100 # Number of frames

a = 0.06 

ar = a+(fr*0.01)

ct = 1
w = 0
ex = 0.01

e = 0
ciclo = 0
ec = float(1)/40 


def update(*args) :
  pyplot.clf()
  global l,a,ar,ct,fr,w,ex,vdf,e,ec,ciclo
  
  c = 0
  
  
  fator = np.linspace(0.01, 1, num=41)
  if ct < 41:
     cq = 0
     
     
     
     for n in l : # first part
       
       square3(n[0],n[1],n[2]*fator[ct],0.005,a,ar,c,0,e) 
    
       cq +=1
       c +=1
     e = e + ec
     if e >= 1.0 :
         e = 1.0
     
  
  else :
     c = 0
     cq = 0
      
     for n in l : # second part
           square2(n[0],n[1],n[2],0.005,a,ar,c,vdf["sink"][cq]) 
           
           
           cq +=1
           c +=1
     
     vdf = vdf+vdf/7
        
  cq = 0
  ct +=1
  
  if ct <= fr/2 :
      a  +=0.01
      ar -=0.01
      ex += 0.01
      
  else :
      a -=0.01  
      ar +=0.01
      ex -= 0.01
 
    
  return ()
  


def init() :
    print ""
    
    return()

anim = animation.FuncAnimation(fig, update, init_func=init, blit = True, frames=fr, repeat = False) 

                              
sf = "squares.gif"      
Sname = "C:\Users\Vader\Desktop\_" + sf  # change the path if you like 
         
anim.save(Sname, writer="imagemagick", fps=24) # fps = frames per second, higher the number faster it goes.


# You must have imagemagick installed in you computer :
# https://www.imagemagick.org/script/index.php
#
# Mine is installed in C:\program files\

      


