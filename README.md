# EXPT-6-Simulation-of-Multirate-DSP-using-Decimation-and-Interpolation

# AIM: 

# To perform and verify Multirate-DSP-using-Decimation-and-Interpolation.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
    clear; 
    clc; 
    close; 
    n = 0:%pi/50:2*%pi; 
    x = sin(%pi*n); //original signal 
    M=input('Enter the downsampling factor'); 
    L=input('Enter the upsampling factor'); 
    //Down Sampling 
    downsampling_x = x(1:M:length(x)); 
    disp(x,'Input signal x(n)='); 
    disp(downsampling_x,'Downsampled Signal'); 
    figure(1); 
    subplot(2,1,1) 
    plot2d3(1:length(x),x); 
    xtitle('original singal') 
    subplot(2,1,2) 
    plot2d3(1:length(downsampling_x),downsampling_x); 
    xtitle('Downsampled Signal by a factor of M'); 
    //Upsampling 
    upsampling_x=[]; 
    for i=1:length(x) 
    upsampling_x(1,L*i)=x(i); 
    end 
    disp(x,'Input signal x(n)='); 
    disp(upsampling_x,'Upsampled Signal'); 
    figure(2); 
    subplot(2,1,1); 
    plot2d3(x); 
    title('original signal'); 
    subplot(2,1,2); 
    plot2d3(upsampling_x); 
    title('Upsampled Signal by a factor of L');
    

# OUTPUT: 
<img width="1599" height="899" alt="33c9e5b0-4700-433d-a085-e665c7ef1e9c" src="https://github.com/user-attachments/assets/f0e94fb1-0da6-4cfb-84b3-68e4f74e8f9c" />
<img width="1599" height="899" alt="a6051639-59c5-4757-a7b1-bdf1e1c76735" src="https://github.com/user-attachments/assets/8889b826-4d27-45d7-b4aa-5bf70e56de39" />


# RESULT: 
Thus the Multirate-DSP-using-Decimation-and-Interpolation using python was performed and verified.
