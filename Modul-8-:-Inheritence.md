# Inheritence
`Intheritence` atau pewarisan merupakan konsep menurunkan sifat dari induk ke anaknya. Dalam OOP, penurunan/pewarisan sifat tersebut dilakukan untuk menurunkan isi dari suatu class seperti atribute dan method. Tujuan dari konsep inheritence ini adalah untuk mengurangi `redudansi` dalam penulisan atribut dan method jika suatu class memiliki atribut dan method yang sama dengan class lain. Dalam `inheritence` class yang menurunkan sifatnya disebut `Parent Class/SuperClass` sedangkan yang menerima pewarisan disebut `Child Class/SubClass`.
 
![](https://cdn-images-1.medium.com/max/1080/1*gRily1Y6mlrOETJeKRgvgw.png)

Pada gambar di atas terdapat class induk dengan nama `Employee` dan 2 kelas turunan dengan nama masing masing `FullTmeEmployee` dan `PartTimeEmployee`. Kedua kelas turunan tersebut mewarisi seluruh atribute dan method yang dimiliki induknya dan masing masing dari class turunan tersebut memiliki atribute dan method tambahannyaa masing masing yang tidak dimiliki class induk atau parentnya.

Berikut merupakan penerapan inheritence : 
``````Java
class Employee{
    String name;
    Date started;
    public void setName(String name){
        this.name = name;
    }

    public void setStarted(Date started){
        this.started = started
    }
}

class FullTimeEmploye extends Employee{
    Integer pensiontier;
    public void setPensiontier(Integer pensiontier){
        this.pensiontier  = pensiontier;
    }
}

class PartTImeEmployee extends Employee{
    Integer houseworked;
    public void setHouseworked(Integer houseworked){
        this.houseworked = houseworked;
    }
}
``````
Dengan menggunakan kode program di atas, maka seluruh isi dari superClass juga akan menjadi milik subClass. Kemudian juga terdapat perluasan pad method, yang mana pada class goat terdapat perluasan method dengan nama **EatVagatable** dan pada class lion berupa **EatMeat**. Kedua method tersebut tidak dimiliki oleh superclassnya.

Selain itu pada kode program di atas, juga terdapat keyword `super`. Keyword `super` digunakan ketika melakukan overidding terhadap suatu method, tetapi masih ingin menggunakan bentuk dari method milik parentnya sehingga pada prosess overidding tidak diperlukan penulisan ulang di dalam method subclassnya. 
``````Java
class Lion extends Animal{
    Lion(String Species){
        super(Species);
    }
    void EatMeat(){
        System.out.println(Species + "Eat Meat");
    }
}
``````
Pada kode program di atas terdapat `super(Species)` maksud hal tersebut adalah subclass ingin menjalankan kode program yang sama dengan superclassnya. Pada kode program di atas, `super(Species)` merujuk pada 
``````Java
class Animal {
    String Species;
    Animal(String Species){
        this.Species = Species;
    }
}
``````