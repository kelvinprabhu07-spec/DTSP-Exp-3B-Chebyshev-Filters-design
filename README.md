# EXP 3B: IIR-CHEBYSHEV-FITER-DESIGN

## AIM: 

 To design an IIR Chebyshev filter  using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (LPF): 
~~~scilab

clc;
clear;
xdel(winsid());

fs = 8000;

N_lp = 4;
wc_lp = [1000/(fs/2), 0];

hz_lp = iir(N_lp, 'lp', 'cheb1', wc_lp, [0.1, 0]);

[h,f] = frmag(hz_lp,512);

f = f*fs;
m = 20*log10(max(abs(h),0.001));

plot(f,m);
title("IIR Chebyshev LPF (Cutoff = 1000 Hz)");
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
xgrid();
~~~


## PROGRAM (HPF): 

~~~scilab

clc;
clear;
xdel(winsid());

fs = 8000;

N_hp = 4;
wc_hp = [2000/(fs/2), 0];

hz_hp = iir(N_hp, 'hp', 'cheb1', wc_hp, [0.1, 0]);

[h,f] = frmag(hz_hp,512);

f = f*fs;
m = 20*log10(max(abs(h),0.001));

plot(f,m);
title("IIR Chebyshev HPF (Cutoff = 2000 Hz)");
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
xgrid();
~~~
## PROGRAM (BPF):

~~~scilab
clc;
clear;
xdel(winsid());

fs = 8000;

N_bp = 4;
wc_bp = [1200/(fs/2), 2200/(fs/2)];

hz_bp = iir(N_bp, 'bp', 'cheb1', wc_bp, [0.1, 0]);

[h,f] = frmag(hz_bp,512);

f = f*fs;
m = 20*log10(max(abs(h),0.001));

plot(f,m);
title("IIR Chebyshev BPF (1200 - 2200 Hz)");
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
xgrid();
~~~

## PROGRAM (BSF): 
~~~scilab

clc;
clear;
xdel(winsid());

fs = 8000;

N_bs = 4;
wc_bs = [1200/(fs/2), 2200/(fs/2)];

hz_bs = iir(N_bs, 'sb', 'cheb1', wc_bs, [0.1, 0]);

[h,f] = frmag(hz_bs,512);

f = f*fs;
m = 20*log10(max(abs(h),0.001));

plot(f,m);
title("IIR Chebyshev BSF (1200 - 2200 Hz)");
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
xgrid();
~~~


## OUTPUT (LPF) : 
<img width="374" height="290" alt="image" src="https://github.com/user-attachments/assets/2bc15325-506e-40d1-b619-12233d0dfa66" />


## OUTPUT (HPF) : 
<img width="400" height="288" alt="image" src="https://github.com/user-attachments/assets/8634858d-3974-403b-b86c-b25055c7a74b" />


## OUTPUT (BPF) : 

<img width="370" height="301" alt="image" src="https://github.com/user-attachments/assets/5178a12f-4f1f-4855-a0a9-0a628d0db764" />

## OUTPUT (BSF) : 
<img width="393" height="289" alt="image" src="https://github.com/user-attachments/assets/efb94dea-d3d7-4c25-b6e7-c8d24c5956f3" />


## RESULT: 
Thus, the IIR Chebyshev Low Pass, High Pass, Band Pass and Band Stop filters were successfully designed using SCILAB, and their frequency responses were obtained.
