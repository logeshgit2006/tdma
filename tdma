clc; clear; close all; 
 
% Step 1: Parameters 
N = 20;                % Number of data bits per user 
num_users = 5;         % Total users 
 
% Step 2: Generate random user data (+1/-1 for BPSK) 
data = randi([0 1], num_users, N)*2 - 1; 
 
% Step 3: TDMA slot assignment 
tdma_frame = zeros(1, N*num_users); 
slot_len = N; 
 
for k = 1:num_users 
    tdma_frame((k-1)*slot_len+1:k*slot_len) = data(k,:); 
end 
 
% Step 4: Receiver - Extract slots 
recovered_data = zeros(num_users,N); 
for k = 1:num_users 
    recovered_data(k,:) = tdma_frame((k-1)*slot_len+1:k*slot_len); 
end 
 
% ----------- PLOTS ----------------- 
figure; 
for k = 1:num_users 
    subplot(num_users,1,k); 
    stem(data(k,:),'filled'); ylim([-1.5 1.5]); 
    title(['Original User ',num2str(k),' Data']); 
end 
 
figure; 
stairs(tdma_frame,'LineWidth',1.2); 
title('Composite TDMA Signal (Frame)'); 
 
figure; 
for k = 1:num_users 
    subplot(num_users,1,k); 
    stem(recovered_data(k,:),'filled'); ylim([-1.5 1.5]); 
    title(['Recovered User ',num2str(k),' Data']); 
end
