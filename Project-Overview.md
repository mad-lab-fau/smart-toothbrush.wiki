# Smart Toothbrush 

![Screenshot (1005)](https://github.com/mad-lab-fau/smart-toothbrush/assets/96525491/bf7a0bf4-2cda-4c47-9afb-319e9179d997)


In this project, we would like to introduce our smart toothbrush by explaining how we are currently using and building it at the Machine Learning and Data Analytics Lab at FAU (https://www.mad.tf.fau.de/). 

# 

## Smart Toothbrush Data
- Each text file begins with a header containing the **Reset_boot** and **Boot** counter
- The current timestamp is then writtin in this format: **dd.mm.yyyy - HH:MM:ss**
 

The six **acceleration** and **gyroscope** values are written to the text file in the following order

| Gx | Gx | Gy | Gz | X | Y | Z |
|----|----|----|----|---|---|---|


The following example data was recorded by the smart toothbrush:

## File 1

`0. Reset_boot, 1. Boot:`  
`Recording started at:`  
`8.4.2024 - 20:25,32`  
`Gx;Gy;Gz;X;Y;Z`  
`0.02;-0.04;0.00;0.43;0.02;0.92 `  
`0.02;-0.04;0.00;0.44;0.02;0.92`  
`0.02;-0.04;-0.00;0.43;0.03;0.92`  
`0.02;-0.04;0.00;0.43;0.04;0.92`  
...
## The processor goes into sleep mode 
## File 2
`1. Reset_boot, 2. Boot:`  
`Recording started at:`  
`8.4.2024 - 20:25,48`  
`Gx;Gy;Gz;X;Y;Z`  
`0.02;-0.04;0.00;0.44;0.02;0.92`  
`0.02;-0.04;0.00;0.44;0.02;0.92`  
`0.02;-0.04;-0.00;0.44;0.03;0.92`  
`0.02;-0.03;0.00;0.44;0.03;0.92`  
...  
## The processor goes into sleep mode
## File 3 
`2. Reset_boot, 3. Boot:`  
`Recording started at:`  
`8.4.2024 - 20:26,16`  
`Gx;Gy;Gz;X;Y;Z`  
`0.02;-0.04;0.00;0.43;0.03;0.92`  
`0.02;-0.04;0.00;0.43;0.03;0.92`  
`0.02;-0.04;0.00;0.44;0.03;0.91`  
`0.01;-0.04;0.00;0.44;0.03;0.92`  
...  