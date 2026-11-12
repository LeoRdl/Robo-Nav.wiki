# Montagem do sensor ultrassônico

O sensor ultrassônico HC-SR04 mede a distância até um objeto usando ondas sonoras invisíveis (ultrassom), funcionando exatamente como o sonar de um morcego. Ele emite um som, espera o eco voltar e calcula a distância com base no tempo dessa viagem.

<img width="500" height="221" alt="Robô Chappie (1)" src="https://github.com/user-attachments/assets/ad0e4e95-0ccf-40e4-bf40-fe8dbfb2f1b5" />


## Como o processo acontece

****Disparo do som. O microcontrolador (como um Arduino) envia um sinal elétrico rápido para o pino Trig, fazendo o sensor emitir 8 pulsos de som muito agudos que o ouvido humano não escuta.
****Reflexão no obstáculo. Essas ondas sonoras viajam pelo ar em linha reta até baterem em algum objeto sólido à frente.
****Captação do eco. O som reflete no objeto, volta para o sensor e é captado pelo receptor, que avisa o microcontrolador através do pino Echo.
Cálculo da distância. O sistema mede quanto tempo o som demorou para ir e voltar e divide esse valor por dois, multiplicando o resultado pela velocidade do som no ar (cerca de 340 m/s).


