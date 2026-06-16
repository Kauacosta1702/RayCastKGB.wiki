
## Refências  
https://medium.com/@pkillman2000/raycast-in-unity-4c1895dc33d6  
https://github.com/alinefbrito  
https://www.youtube.com/watch?v=z1ZIOicytBA  
https://docs.unity3d.com/ScriptReference/Collider.OnTriggerEnter.html
https://unity.com/pt/blog/author-scenes-and-prefabs-with-verson-control  
https://docs.unity3d.com/ScriptReference/Input.GetKeyDown.html
https://docs.unity3d.com/ScriptReference/Vector3.MoveTowards.html
https://docs.unity3d.com/ScriptReference/Object.Instantiate.html

## Cena
A cena foi desenvolvida com o objetivo de demonstrar a implementação do Raycast na Unity. O principal desafio do jogo é impedir que os patos alcancem os milhos. Para isso, são utilizados três tipos de Raycast: um responsável por destruir os patos individualmente, outro para identificar a quantidade de patos presentes na cena e um terceiro que permite eliminar os patos dentro de uma determinada área circular de alcance. Além disso, o objeto primitivo utilizado no jogo é o cubo, que possui a função de proteger os milhos contra o avanço dos patos.

## Conceitos aplicados  
Para o desenvolvimento deste projeto, foram utilizados diversos conceitos de desenvolvimento de jogos, principalmente os diferentes tipos de Raycast disponíveis na Unity, como o Raycast Linear, Sphere Cast e Box Cast. Além disso, foi criado um prefab de um pato, que aparece na área delimitada da cena a cada 4 segundos.

Como objeto primitivo, foi utilizado um cubo, cuja função é bloquear a passagem dos patos. Esses prefabs possuem como objetivo alcançar o objeto milho presente na cena, enquanto o jogador deve impedir que isso aconteça utilizando os recursos de Raycast implementados no projeto.

## Alunos
Bruna Rosa Bueno  
Kauã Costa de Oliveira

## Link do projeto  
https://github.com/Kauacosta1702/RayCastKGB.wiki.git