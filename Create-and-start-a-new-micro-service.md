- copy the skeleton_ms.py file and implement you code in the onMessage(message) method 
    - cp skeleton_ms.py my_ms.py
    - implement your code in the onMessage method

- register, start and test your service
    - start python
    - in python: 
        - import alix
        - alix.add('myMicroservice', 'myMicroservice:myMessage', '/home/alix/my_ms.py','/home/alix/my_ms.config' , 'this is a short description of my micro service')
        - alix.start('myMicroservice')
        - alix.sendMessage('myMicroservice:myMessage', 'Hello, World!'):


