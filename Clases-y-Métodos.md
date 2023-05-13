Clases:

Una clase es una plantilla que define la estructura y el comportamiento de un objeto. Puedes pensar en una clase como un plano para construir objetos. Una clase se define mediante la palabra clave "class", seguida del nombre de la clase en CamelCase. Aquí hay un ejemplo simple de una clase en Python:

Una clase también puede contener variables, a las que se conoce con el nombre de atributos. Para crear atributos definimos un método especial llamado __init__(), que es invocado por Python automáticamente siempre que se crea una instancia de la clase (conocido también como constructor o inicializador).

Ejemplo de clase:

![image](https://github.com/ProOrientadaObjetos-P-D-AA2023/deber-2-raul8005/assets/115649621/bda00608-4af1-433c-976a-b62f42a237b8)


Métodos:

Los métodos de clase son métodos que se usan para realizar operaciones en el ámbito de clase y NO al generar una instancia. Para crear un método de clase, debemos usar el decorador @classmethod y en el método debemos añadir como primer parámetro cls.

Al igual que pasaba con self, podemos emplear cualquier nombre, aunque por convención se recomienda cls que viene de class. Este parámetro se emplea para acceder a los atributos de la clase y a otros métodos, siempre y cuando también sean métodos de clase o estáticos.

Ejemplo de Método:
![image](https://github.com/ProOrientadaObjetos-P-D-AA2023/deber-2-raul8005/assets/115649621/80af651a-9633-422b-99ba-317810d70434)


Referencias bibliograficas:

https://tutorial.recursospython.com/clases/\
https://cosasdedevs.com/posts/metodos-clase-metodos-estaticos-python/