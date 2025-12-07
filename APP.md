
# Présentation des modèles de conception

### Sommaire 
- [Objet Composite](#objet-composite)
  - [Introduction](#introduction)
  - [Objectifs du modèle](#objectifs-du-modèle)
  - [Structure du modèle](#structure-du-modèle)
  - [Avantages](#avantages)
  - [Inconvénients](#inconvénients)
  - [Exemple d'une implémentation en Java](#exemple-dune-implémentation-en-java)
  - [Conclusion](#conclusion)
- [Fabrique Abstraite](#fabrique-abstraite)
  - [Introduction](#introduction-1)
  - [Structure du modèle](#structure-du-modèle-1)
  - [Avantages](#avantages-1)
  - [Exemple d'une implémentation en Java](#exemple-dune-implémentation-en-java-1)
  - [Conclusion](#conclusion-1)
- [Sources](#Sources)

## Objet Composite
### Introduction 
Le modèle de conception **Composite** permet de manipuler de la même manière les objets simples que les objets composés. Nous créons donc une structure d'objets facile à comprendre réduisant ainsi le risque d'erreur du code. <br>
Pour mieux comprendre ce modèle de conception, nous vous proposons un simple exemple ; <br>
Un arbre complet représenterait l'ensemble de la structure (la hiérarchie d'objet). Dans cet arbre, les feuilles sont les objets simples (elles ne contiennent pas d'autres objets) et les branches sont les objets composites (elles contiennent des feuilles). L'objectif du modèle de conception est de traiter les feuilles et les branches de la même manière grâce à une interface commune. 


### Objectifs du modèle
Comme vu précédemment l'objectif de ce pattern est de : 
* Unifier le code (l'interface) des objets simples et composites
* Traiter la hiérarchie complète comme un seul objet

### Structure du modèle
Ce modèle de conception se compose de 3 rôles principaux : 
* l'interface (ou classe abstraite) qui gère les opérations communes de la hiérarchie
* les feuilles, objets simples (sans sous-composants), qui implémentent les opérations de l'interface
* les composites, objets complexes (avec sous-composants ; eux-mêmes feuille ou composite), qui changent certaines méthodes pour les adapter au fait qu'ils aient des enfants (pour le parcours par exemple)

### Avantages
- Manipulation facile dans une hiérarchie complexe
- Ajout de nouveaux composants 
- Flexibilité 
- Extensibilité

### Inconvénients 
- Gestion d'objets complexes
- Mise en oeuvre difficile

### Exemple d'une implémentation en Java 
Pour mieux comprendre la hiérarchie, nous vous proposons l'implémentation d'une hiérarchie de fichiers. Dans cette hiérarchie, le système(l'arbre) contient des dossiers et des fichiers ; les dossiers (branches) peuvent en contenir d'autres ainsi que des fichiers ; et les fichiers (feuilles) ne contiennent rien. <br>
Pour implémenter cela (avec notre modèle de conception) nous allons, tout d'abord, créer l'interface ComposantSysteme qui gère les opérations comme si nous ne savions pas si nous traitons un dossier ou un fichier. <br>
Voici une implémentation de ComposantSysteme : 

![ObjetComposite](https://raw.githubusercontent.com/julesfuselier/wiki-design-pattern/main/ObjetComposite.jpg)

```java
import java.util.List;

public interface ComposantSysteme {
    void afficher(String niveau);
    void ajouterFichier(Fichier fichier);
    void ajouterDossier(Dossier dossier);
    List<ComposantSysteme> getSousComposant();
    String getNom();
    int getTaille();
}
```

Ensuite nous avons besoin d'une implémentation de l'interface, la classe Fichier. Si nous reprenons l'exemple de l'arbre, un fichier en est une feuille. <br>
Voici une implémentation de Fichier : 
```java

import java.util.Collections;
import java.util.List;

public class Fichier implements ComposantSysteme {
    private String nom;
    private int taille;

    public Fichier(String nom, int taille) {
        this.nom = nom;
        this.taille = taille;
    }

    @Override
    public String getNom() {
        return this.nom;
    }

    @Override
    public int getTaille() {
        return this.taille;
    }


    @Override
    public void afficher(String niveau) {
        System.out.println(niveau + "Fichier " + nom + "( " + taille + "Ko)");
    }

    //lance une exception car un fichier est une feuille
    @Override
    public void ajouterFichier(Fichier fichier) {
        throw new UnsupportedOperationException("Impossible d'ajouter un fichier directement à un fichier (feuille).");
    }

    //lance une exception car un fichier est une feuille
    @Override
    public void ajouterDossier(Dossier dossier) {
        throw new UnsupportedOperationException("Impossible d'ajouter un dossier directement à un fichier.");
    }

    @Override
    public List<ComposantSysteme> getSousComposant() {
        return Collections.emptyList();
    }
}

```

Pour finir, nous allons implémenter la classe Dossier (représentant la branche de notre exemple). Cette classe est une composite ; une famille peut contenir des fichiers et des dossiers. <br>
Voici une implémentation possible de la classe Dossier : 
```java

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Dossier implements ComposantSysteme {
    private String nom;
    private List<ComposantSysteme> sousComposants;

    public Dossier(String nom) {
        this.nom = nom;
        this.sousComposants = new ArrayList<>();
    }

    @Override
    public String getNom(){
        return nom;
    }

    @Override
    public int getTaille(){
        int total = 0;
        for (ComposantSysteme composant : sousComposants) {
            total += composant.getTaille();
        }
        return total;
    }

    @Override
    public void afficher(String niveau) {
        System.out.println(niveau + "Dossier " + nom + "/ (" + getTaille() + " Ko)");
        for (ComposantSysteme composant : sousComposants) {
            composant.afficher(niveau + "  ");
        }
    }

    @Override
    public void ajouterFichier(Fichier fichier) {
        sousComposants.add(fichier);
    }

    @Override
    public void ajouterDossier(Dossier dossier) {
        sousComposants.add(dossier);
    }

    @Override
    public List<ComposantSysteme> getSousComposant() {
        return Collections.unmodifiableList(sousComposants);
    }

    public void retirerComposant(ComposantSysteme composant) {
        sousComposants.remove(composant);
    }

}

```

Une utilisation de cette hiérarchie pourrait être : <br>
```java
public class Main{
    public static void main(String[] args) {

        //Création des fichiers (feuilles)
        Fichier fichier1 = new Fichier("readme.txt", 5);
        Fichier fichier2 = new Fichier("photo.jpg", 250);
        Fichier fichier3 = new Fichier("video.mp4", 1500);
        Fichier fichier4 = new Fichier("Main.java", 30);
        Fichier fichier5 = new Fichier("Utils.java", 20);

        //Création des dossiers (branches)
        Dossier dossierDocuments = new Dossier("Documents");
        dossierDocuments.ajouterFichier(fichier1);

        Dossier dossierImages = new Dossier("Images");
        dossierImages.ajouterFichier(fichier2);

        Dossier dossierVideos = new Dossier("Videos");
        dossierVideos.ajouterFichier(fichier3);


        //Mise des fichier dans des dossiers
        Dossier dossierProjets = new Dossier("Projets");
        Dossier dossierProjetJava = new Dossier("ProjetJava");
        dossierProjetJava.ajouterFichier(fichier4);
        dossierProjetJava.ajouterFichier(fichier5);
        dossierProjets.ajouterDossier(dossierProjetJava);
        dossierDocuments.ajouterDossier(dossierProjets);

        //Création du dossier racine
        Dossier racine = new Dossier("MonOrdinateur");
        racine.ajouterDossier(dossierDocuments);
        racine.ajouterDossier(dossierImages);
        racine.ajouterDossier(dossierVideos);

        racine.afficher("");

    }

}
```

La sortie de ce programme donne : 
```
Dossier MonOrdinateur/ (1805 Ko)
  Dossier Documents/ (55 Ko)
    Fichier readme.txt( 5Ko)
    Dossier Projets/ (50 Ko)
      Dossier ProjetJava/ (50 Ko)
        Fichier Main.java( 30Ko)
        Fichier Utils.java( 20Ko)
  Dossier Images/ (250 Ko)
    Fichier photo.jpg( 250Ko)
  Dossier Videos/ (1500 Ko)
    Fichier video.mp4( 1500Ko)

```

### Conclusion 
Le modèle de conception Composite est une façon de résoudre les problèmes liés à la gestion des hiérarchies. Il permet également de simplifier le code en traitant les objets simples et complexes de la même manière. 

## Fabrique Abstraite
### Introduction
Le modèle de conception **Fabrique Abstraite** permet de créer des familles d’objets apparentés sans préciser leur classe concrète. Ce modèle de conception est utile lorsque :
* Vous devez créer des familles de produits différents qui sont utilisés ensemble
* Vous voulez que les objets d'une même famille soient compatibles 

Il permet de créer un objet sans avoir à spécifier la classe exacte de l'objet. Pour cela, nous créons une interface (la fabrique abstraite) qui déclare des méthodes de création pour chaque type de produits. Nous créons également des fabriques concrètes qui implémentent les méthodes de créations pour créer des produits d'une famille (une fabrique concrète = une famille).


### Structure du modèle
* Interfaces de produits abstraits qui déclarent les opérations communes à tous les produits d'un type
* Produits concrets qui contiennent les différents implémentations des produits abstraits (regroupés par famille)
* Interface de fabrique abstraite qui déclare les méthodes de création peu importe le type de produits
* Fabriques concrètes qui implémentent les méthodes de créations pour produire des objets d'une famille 
* Code principal qui utilise uniquement les interfaces abstraites (produits et fabrique)


### Avantages
* Garantit la compatibilité des produits d'une même famille 
* Code de création centralisé 
* Possibilité d'ajouter de nouvelles variantes sans changer le code déjà existant


### Exemple d'une implémentation en Java 
Pour mieux comprendre ce modèle de conception, nous vous proposons l'implémentation d'un système utilisé par un magasin de meubles.Ils doivent créer des meubles (les vendre) comme des chaises, des sofas ou encore des tables basses tous dans différents styles comme moderne, victorien et art déco. Leur problème étant qu'ils doivent garantir aux clients qu'ils auront des meubles d'un même style (le client ne veut pas une chaise moderne avec un sofa victorien). <br>

![FabriqueAbstraite](https://raw.githubusercontent.com/julesfuselier/wiki-design-pattern/main/FabriqueAbstraite.jpg)

Pour cela, nous allons crée les interfaces de nos différents produits (chaise, sofa et table basse) :  
```java
public interface Chaise {
    void sasseoir();
    String getStyle();
}

public interface Sofa {
    void sasseoir();
    String getStyle();
}

public interface TableBasse {
    void poserObjet();
    String getStyle();
}
```

Ensuite, nous devons créer les produits concrets en fonction de leur style (moderne, victorien et artdeco).
```java 
//style moderne
public class ChaiseModerne implements Chaise {
    @Override
    public void sasseoir() {
        System.out.println("Vous êtes assis sur une chaise moderne.");
    }
    
    @Override
    public String getStyle() {
        return "Moderne";
    }
}

public class SofaModerne implements Sofa {
    @Override
    public void sasseoir() {
        System.out.println("Vous êtes assis sur un sofa moderne.");
    }
    
    @Override
    public String getStyle() {
        return "Moderne";
    }
}

public class TableBasseModerne implements TableBasse {
    @Override
    public void poserObjet() {
        System.out.println("Vous posez un objet sur une table basse moderne.");
    }
    
    @Override
    public String getStyle() {
        return "Moderne";
    }
}

//style victorien
public class ChaiseVictorienne implements Chaise {
    @Override
    public void sasseoir() {
        System.out.println("Vous êtes assis sur une chaise victorienne.");
    }
    
    @Override
    public String getStyle() {
        return "Victorien";
    }
}

public class SofaVictorien implements Sofa {
    @Override
    public void sasseoir() {
        System.out.println("Vous êtes assis sur un sofa victorien.");
    }
    
    @Override
    public String getStyle() {
        return "Victorien";
    }
}

public class TableBasseVictorienne implements TableBasse {
    @Override
    public void poserObjet() {
        System.out.println("Vous posez un objet sur une table basse victorienne.");
    }
    
    @Override
    public String getStyle() {
        return "Victorien";
    }
}
//style art déco 
public class ChaiseArtDeco implements Chaise {
    @Override
    public void sasseoir() {
        System.out.println("Vous êtes assis sur une chaise Art Déco.");
    }
    
    @Override
    public String getStyle() {
        return "Art Déco";
    }
}

public class SofaArtDeco implements Sofa {
    @Override
    public void sasseoir() {
        System.out.println("Vous êtes assis sur un sofa Art Déco.");
    }
    
    @Override
    public String getStyle() {
        return "Art Déco";
    }
}

public class TableBasseArtDeco implements TableBasse {
    @Override
    public void poserObjet() {
        System.out.println("Vous posez un objet sur une table basse Art Déco.");
    }
    
    @Override
    public String getStyle() {
        return "Art Déco";
    }
}
```

Nous devons maintenant ajouter l'interface de la fabrique abstraite (celle qui déclare les méthodes de créations pour chaque type de produits abstraits) : 
```java
public interface FabriqueMeuble {
    Chaise creerChaise();
    Sofa creerSofa();
    TableBasse creerTableBasse();
}
```

Pour finir, nous créons les fabriques concrètes (une fabrique = une famille donc un style dans notre exemple). Une fabrique concrète implémente les méthodes de création pour créer les produits de sa famille.
En voici un exemple : 
```java 
public class FabriqueMeubleModerne implements FabriqueMeuble {
    @Override
    public Chaise creerChaise() {
        return new ChaiseModerne();
    }
    
    @Override
    public Sofa creerSofa() {
        return new SofaModerne();
    }
    
    @Override
    public TableBasse creerTableBasse() {
        return new TableBasseModerne();
    }
}

public class FabriqueMeubleVictorien implements FabriqueMeuble {
    @Override
    public Chaise creerChaise() {
        return new ChaiseVictorienne();
    }
    
    @Override
    public Sofa creerSofa() {
        return new SofaVictorien();
    }
    
    @Override
    public TableBasse creerTableBasse() {
        return new TableBasseVictorienne();
    }
}

public class FabriqueMeubleArtDeco implements FabriqueMeuble {
    @Override
    public Chaise creerChaise() {
        return new ChaiseArtDeco();
    }
    
    @Override
    public Sofa creerSofa() {
        return new SofaArtDeco();
    }
    
    @Override
    public TableBasse creerTableBasse() {
        return new TableBasseArtDeco();
    }
}
```

Ainsi, le code client ne travaille qu'avec les interfaces abstraites : 
```java 
public class MagasinMeubles {
    private Chaise chaise;
    private Sofa sofa;
    private TableBasse tableBasse;
    
    public MagasinMeubles(FabriqueMeuble fabrique) {
        chaise = fabrique.creerChaise();
        sofa = fabrique.creerSofa();
        tableBasse = fabrique.creerTableBasse();
    }
    
    public void afficherMeubles() {
        System.out.println("=== Collection de meubles ===");
        System.out.println("Style : " + chaise.getStyle());
        chaise.sasseoir();
        sofa.sasseoir();
        tableBasse.poserObjet();
        System.out.println();
    }
}
```

Le Main de ce code pourrait être : 
```java
public class Main {
    public static void main(String[] args) {
        // Client 1 - Style Moderne
        System.out.println("CLIENT 1 - Style Moderne");
        FabriqueMeuble fabriqueModerne = new FabriqueMeubleModerne();
        MagasinMeubles magasin1 = new MagasinMeubles(fabriqueModerne);
        magasin1.afficherMeubles();

        // Client 2 - Style Victorien
        System.out.println("CLIENT 2 - Style Victorien");
        FabriqueMeuble fabriqueVictorien = new FabriqueMeubleVictorien();
        MagasinMeubles magasin2 = new MagasinMeubles(fabriqueVictorien);
        magasin2.afficherMeubles();

        // Client 3 - Style Art Déco
        System.out.println("CLIENT 3 - Style Art Déco");
        FabriqueMeuble fabriqueArtDeco = new FabriqueMeubleArtDeco();
        MagasinMeubles magasin3 = new MagasinMeubles(fabriqueArtDeco);
        magasin3.afficherMeubles();
    }
}
```

Cet exemple de code nous renverrait en console : 
```
CLIENT 1 - Style Moderne
=== Collection de meubles ===
Style : Moderne
Vous êtes assis sur une chaise moderne.
Vous êtes assis sur un sofa moderne.
Vous posez un objet sur une table basse moderne.

CLIENT 2 - Style Victorien
=== Collection de meubles ===
Style : Victorien
Vous êtes assis sur une chaise victorienne.
Vous êtes assis sur un sofa victorien.
Vous posez un objet sur une table basse victorienne.

CLIENT 3 - Style Art Déco
=== Collection de meubles ===
Style : Art Déco
Vous êtes assis sur une chaise Art Déco.
Vous êtes assis sur un sofa Art Déco.
Vous posez un objet sur une table basse Art Déco.
```
Comme nous pouvons le voir, les clients ne reçoivent des produits que d'un style et pas des mélanges.

### Conclusion
Ce design pattern nous permet de créer des familles d'objets liés tout en garantissant une cohérence entre elles. Le code client n'utilise que les interfaces abstraites ce qui nous permet de créer facilement une nouvelle famille sans avoir à tout modifier.
A ne pas confondre avec le design pattern **Simple Factory**.
Voici les différences entre les deux : <br>
| | Simple Factory | Abstract Factory |
|---|:-------------- |:-----------------|
|Nombre de classe |une seule factory |Autant qu'il y a de familles |
| Flexibilité | Faible | Elevée |
| Pour ajouter un nouvel objet | Modification de la factory | Ajout d'une factory |
| Cohérence entre les objets| Non garantie | Garantie |
| Cas d'utilisation | Créations simples d'objets | Système avec plusieurs familles d'objets |

Dans l'exemple d'utilisation ci-dessus nous devons utiliser le **Abstract Factory** puisque nous avons plusieurs familles d'objets. On aurait pu utiliser le **Simple Factory** si nous avions juste des chaises, des sofas et des tables basses sans style.




### Sources
* [composite](https://www.sfeir.dev/back/les-design-patterns-structurels-composite/)
* [abstract factory 1](https://refactoring.guru/fr/design-patterns/abstract-factory)




