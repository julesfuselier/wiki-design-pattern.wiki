# Présentation des modèles de conception
## Objet Composite
### Introduction 
Le modèle de conception **Composite** permet de manipuler de la même manière les objets simples que les objets composés. Nous créons donc une structure d'objets facile à comprendre réduisant ainsi le risque d'erreur du code. <br>
Pour mieux comprendre ce modèle de conception, nous vous proposons un simple exemple ; <br>
Un arbre complet représenterait l'ensemble de la structure (la hiérarchie d'objet). Dans cet arbre, les feuilles sont les objets simples (elles ne contiennent pas d'autres objets) et les branches sont les objets composites (elles continentes des feuilles). L'objectif du modèle de conception est de traiter les feuilles et les branches de la même manière grâce à une interface commune. 


### Objectifs du modèle
Comme vu précédemment l'objectif de ce pattern est de : 
* Unifier le code (l'interface) des objets simples et composites
* Traiter la hiérarchie complète comme un seul objet

### Structure du modèle
Ce modèle de conception se compose de 3 rôles principaux : 
* l'interface (ou classe abstraite) qui gère les opérations communes de la hiérarchie
* les feuilles, objets simples (sans sous-compostant), qui implémentent les opérations de l'interface
* les composites, objets complexes (avec sous-compostants ; eux-mêmes feuille ou composite), qui changent certaines méthodes pour les adapter au fait qu'ils aient des enfants (pour le parcours par exemple)

### Avantages
- Manipulation facile dans une hiérarchie complexe
- Ajout de nouveaux composants 
- Flexibilité 
- Extensibilité

### Inconvénients 
- Gestion d'objets complexes
- Mise en oeuvre difficile

### Exemple d'une implémentation en Java 
Pour mieux comprendre la hiérarchie, nous vous proposons l'implémentation d'une famille en Java. Dans cette hiérarchie, une famille (plusieurs individus) peut contenir des conjoints et des enfants. <br>
Pour implémenter cela (avec notre modèle de conception) nous allons, tout d'abord, créer l'interface Personne qui gère les opérations communes entre Famille et Individus. <br>
Voici une implémentation de Personne : 
```java
public interface Personne {
    void afficher(int niveau);
    void ajouterEnfant(Personne enfant);
    void ajouterConjoint(Personne conjoint);
    List<Personne> getEnfants();
    Personne getConjoint();
    String getNom();
    int getAge();
    String getSexe();
}
```

Ensuite nous avons besoin d'une implémentation de l'interface, la classe Individus. Si nous reprenons l'exemple de l'arbre, un individus en est une feuille. <br>
Voici une implémentation de Individus : 
```java
public class Famille implements Personne {
    private Personne conjoint1;
    private Personne conjoint2;
    private List<Personne> enfants;

    public Famille(Personne conjoint1, Personne conjoint2) {
        this.conjoint1 = conjoint1;
        this.conjoint2 = conjoint2;
        this.enfants = new ArrayList<>();
    }

    @Override
    public void afficher(int niveau) {
        String indentation = " ".repeat(niveau * 4);
        System.out.println(indentation + "Famille:");
        System.out.println(indentation + "  Conjoints:");
        conjoint1.afficher(niveau + 2);
        conjoint2.afficher(niveau + 2);
        System.out.println(indentation + "  Enfants:");
        for (Personne enfant : enfants) {
            enfant.afficher(niveau + 2);
        }
    }

    @Override
    public void ajouterEnfant(Personne enfant) {
        enfants.add(enfant);
    }

    @Override
    public void ajouterConjoint(Personne conjoint) {
        throw new UnsupportedOperationException("Une famille ne peut pas ajouter de conjoint.");
    }

    @Override
    public List<Personne> getEnfants() {
        return enfants;
    }

    @Override
    public Personne getConjoint() {
        throw new UnsupportedOperationException("Une famille ne peut pas avoir un conjoint unique.");
    }

    @Override
    public String getNom() {
        return conjoint1.getNom() + " & " + conjoint2.getNom();
    }

    @Override
    public int getAge() {
        throw new UnsupportedOperationException("Une famille n'a pas un âge unique.");
    }

    @Override
    public String getSexe() {
        throw new UnsupportedOperationException("Une famille n'a pas un sexe unique.");
    }
}
```

Pour finir, nous allons implémenter la classe Famille (représentant la branche de notre exemple). Cette classe est une composite ; une famille contient des individus (les conjoints et enfants). <br>
Voici une implémentation possible de la classe Famille : 
```java
public class Famille implements Personne {
    private Personne conjoint1;
    private Personne conjoint2;
    private List<Personne> enfants;

    public Famille(Personne conjoint1, Personne conjoint2) {
        this.conjoint1 = conjoint1;
        this.conjoint2 = conjoint2;
        this.enfants = new ArrayList<>();
    }

    @Override
    public void afficher(int niveau) {
        String indentation = " ".repeat(niveau * 4);
        System.out.println(indentation + "Famille:");
        System.out.println(indentation + "  Conjoints:");
        conjoint1.afficher(niveau + 2);
        conjoint2.afficher(niveau + 2);
        System.out.println(indentation + "  Enfants:");
        for (Personne enfant : enfants) {
            enfant.afficher(niveau + 2);
        }
    }

    @Override
    public void ajouterEnfant(Personne enfant) {
        enfants.add(enfant);
    }

    @Override
    public void ajouterConjoint(Personne conjoint) {
        throw new UnsupportedOperationException("Une famille ne peut pas ajouter de conjoint.");
    }

    @Override
    public List<Personne> getEnfants() {
        return enfants;
    }

    @Override
    public Personne getConjoint() {
        throw new UnsupportedOperationException("Une famille ne peut pas avoir un conjoint unique.");
    }

    @Override
    public String getNom() {
        return conjoint1.getNom() + " & " + conjoint2.getNom();
    }

    @Override
    public int getAge() {
        throw new UnsupportedOperationException("Une famille n'a pas un âge unique.");
    }

    @Override
    public String getSexe() {
        throw new UnsupportedOperationException("Une famille n'a pas un sexe unique.");
    }
}
```

Une utilisation de cette hiérarchie pourrait être : <br>
```java
public static void main(String[] args) {
    Personne philippe = new Individu("Philippe", 62, "Homme");
    Personne isabelle = new Individu("Isabelle", 57, "Femme");
    Famille grandsParents = new Famille(philippe, isabelle);

    Personne erwan = new Individu("Erwan", 33, "Homme");
    Personne amelie = new Individu("Amélie", 34, "Femme");
    Famille familleParent1 = new Famille(erwan, amelie);

    Personne alan = new Individu("Alan", 30, "Homme");
    Personne katell = new Individu("Katell", 27, "Femme");
    Personne mathys = new Individu("Mathys", 5, "Homme");


    familleParent1.ajouterEnfant(mathys);
    grandsParents.ajouterEnfant(familleParent1);
    grandsParents.ajouterEnfant(alan);
    grandsParents.ajouterEnfant(katell);

    System.out.println("Arbre généalogique des grands-parents:");
    grandsParents.afficher(0);

}
```
Nous créons ici une Famille ayant 3 générations ; les grands-parents (philippe et isabelle), les enfants (erwan et amelie) et les petits-enfants (alan, katell et mathys). <br>
La sortie de ce programme donne : 
```
Arbre généalogique des grands-parents: 
Famille:
  Conjoints:
        Philippe, 62 ans, Homme
        Isabelle, 57 ans, Femme
  Enfants:
        Famille:
          Conjoints:
                Erwan, 33 ans, Homme
                Amélie, 34 ans, Femme
          Enfants:
                Mathys, 5 ans, Homme
        Alan, 30 ans, Homme
        Katell, 27 ans, Femme
```

### Conclusion 
Le modèle de conception Composite est une façon de résoudre les problèmes liés à la gestion des hiérarchies. Il permet également de simplifier le code en traitant les objets simples et complexes de la même manière. 

## Fabrique Abstraite
### Introduction
Le modèle de conception **Fabrique Abstraite** permet de ne pas avoir à modifier tout votre code lorsque vous décider de changer la façon de créer un objet. Ce modèle de conception est utile lorsque :
* La structure est indépendant de la création des objets qu'il utilise
* La structure est capable de créer des objets d'une même famille (les sous-classes) 

Il permet de créer un objet sans avoir à spécifier la classe exacte de l'objet. Pour cela, nous créons une interface (ou classe abstraite), et des sous-classes. L'interface définie une méthode de création qui est implémentée par les sous-classes pour créer des objets de différentes classes. Nous pouvons donc créer nos objets sans avoir à connaître l'implémentation.


### Structure du modèle
* Interface qui créer des objets de différentes classes sans leurs implémentation
* Sous-classes qui implémentent 


### Avantages
* Permet de travailler sur un objet en même temps qu'un autre développeur implémente l'objet
* Permet de changer l'implémentation d'un objet sans avoir à modifier la création de cet objet


### Exemple d'une implémentation en Java 
Pour mieux comprendre ce modèle de conception, nous vous proposons l'implémentation d'une simple méthode (canHaveNaturalSatellite) retournant une String qui diffère selon la classe à laquelle appartient l'objet. <br>
Pour cela, nous devons tout d'abord créer une interface (Celestial) qui contient la méthode sans l'implémenter : 
```java
public interface Celestial {
    String canHaveNaturalSatellite();
}
```

Ensuite, nous devons créer les classes qui implémentent l'interface (ici Planet, Star et ManMadeSatellite). Les classes implémentent l'interface d'une façon différente chacune : 
```java 
public class Planet implements Celestial {
    @Override
    public String canHaveNaturalSatellite() {
        return "Une planete peut avoir des satellites naturels";
    }
}

public class Star implements Celestial {
    @Override
    public String canHaveNaturalSatellite() {
        return "Une étoile peut avoir des satellites naturels";
    }
}

public class ManMadeSatellite implements Celestial {
    @Override
    public String canHaveNaturalSatellite() {
        return "Un satellite construit par l'homme a très peu de chance d'avoir des satellites naturels";
    }
}

```

Pour finir, la classe CelestialFactory crée une instance des 3 classes précédentes (en fonction d'une String passée en paramètre) : 
```java
public class CelestialFactory {
    
    public static Celestial getCelestial(String type) {
        if (Objects.isNull(type)) {
            return null;
        }
        
        return switch (type.toUpperCase()) {
            case "PLANET" -> new Planet();
            case "STAR" -> new Star();
            case "SATELLITE", "MANMADESATELLITE" -> new ManMadeSatellite();
            default -> null;
        };
    }
}
```

Ainsi, pour créer une instance d'une objet celeste (planet, star ou ManMadeSatellite) nous avons juste à appeler la méthode getCelestial() comme suit : 
```java 
Celestial planet = CelestialFactory.getCelestial("PLANET");
System.out.println(planet.canHaveNaturalSatellite());

Celestial star = CelestialFactory.getCelestial("STAR");
System.out.println(star.canHaveNaturalSatellite());

Celestial manMadeSatellite = CelestialFactory.getCelestial("STARLINK");
System.out.println(manMadeSatellite.canHaveNaturalSatellite());
```

Cet exemple de code nous renverrait en console : 
```
Une planete peut avoir des satellites naturels
Une étoile peut avoir des satellites naturels
Un satellite construit par l'homme a très peu de chance d'avoir des satellites naturels
```

### Conclusion
Ce design pattern nous permet de créer des objets en fonction de la situation, sans avoir à connaître à l'avance la classe de l'objet. Cela rend notre code plus flexible et plus facile à maintenir.

