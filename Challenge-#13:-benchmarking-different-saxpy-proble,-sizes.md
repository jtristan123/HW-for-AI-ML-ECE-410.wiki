# benchmarking different saxpy proble, sizes
### **time to get our black leather jackets!!** 
![rtx-5090-jensen-huang](https://github.com/user-attachments/assets/afdcdc61-46da-411a-a7a7-966649b7abed)
 
# Goals:
* set up CUDA dev denvironment
* modify CUDA code
* profile and optimize the implementation
* compare and visualize the performance
### WHAT IS CUDA?
soo cuda is to program NVIDIA GPUS to run calculations at the same time in parallel
### what is SAXPY problems?
AX + Y its math for the GPU to compute
# Tasks:
set up CUDA development environment first time doing this lets see how it goes
good thing I have a GPU 1660ti, (dreaming of a 50 series)

after speading hours on setting up the evnment
I GOT CUDA ON VSCODE!! 
![cudaonvs](https://github.com/user-attachments/assets/9a7d1fa2-56b7-466f-b438-acd226a9b5ae)
# Testing Results:
Testing it and execution time:
From 2^N, N = 15, 16, ... 25

![Untitled](https://github.com/user-attachments/assets/f4df7f17-fcd4-493d-879c-e7425c3470a9)

# Bar Plot:

![3](https://github.com/user-attachments/assets/ed9e52ef-875b-46cc-ba8a-55f743f12b9a)

Question:
Why is the low 2^15 slower than the rest?







