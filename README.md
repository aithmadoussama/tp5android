# LAB 5 – Convertisseur Température & Distance (Fragments + Onglets)


## Description
Ce projet est une application Android développée avec **Android Studio**.  
Il s'agit d'un TP (Travaux Pratiques) qui illustre l'utilisation de composants Android modernes comme les **Fragments** et **ViewPager2** pour créer une navigation fluide entre plusieurs écrans.

---

## Architecture du projet

L’application suit une architecture simple basée sur les composants Android standards :

- **Activity principale** : contient le `ViewPager2`
- **Fragments** : représentent les différentes pages
- **Adapter (ViewPagerAdapter)** : gère le passage entre les fragments
- **Layouts XML** : définissent les interfaces utilisateur
- **Resources (res/)** : images, strings, styles…

### Structure des dossiers

````
lab5/
│── app/
│ ├── java/com/example/lab5/
│ │ ├── MainActivity.java
│ │ ├── ViewPagerAdapter.java
│ │ ├── Fragment1.java
│ │ └── Fragment2.java
│ │
│ ├── res/
│ │ ├── layout/
│ │ ├── drawable/
│ │ ├── values/
│ │
│ └── AndroidManifest.xml
│
│── gradle/
│── build.gradle.kts
│── settings.gradle.kts
│── gradle.properties

````

---

## Technologies utilisées

- **Java**
- **Android Studio**
- **ViewPager2**
- **Fragments**
- **XML (UI Layouts)**
- **Gradle (Kotlin DSL)**

---

## Fonctionnalités

- Navigation entre plusieurs fragments via **swipe**
- Interface dynamique et modulaire
- Organisation claire du code
- Utilisation d’un **ViewPagerAdapter**

---

## Exemple de composant clé

### ViewPagerAdapter

```java
public class ViewPagerAdapter extends FragmentStateAdapter {

    public ViewPagerAdapter(@NonNull FragmentActivity fragmentActivity) {
        super(fragmentActivity);
    }

    @NonNull
    @Override
    public Fragment createFragment(int position) {
        if (position == 0) {
            return new Fragment1();
        } else {
            return new Fragment2();
        }
    }

    @Override
    public int getItemCount() {
        return 2;
    }
}

```

## Objectifs pédagogiques

Ce TP permet de comprendre :

Le cycle de vie des Fragments
L'utilisation de ViewPager2
La navigation entre écrans
La structuration d’un projet Android
La séparation entre UI et logique métier

## Captures d'ecran
<img width="574" height="1280" alt="image" src="https://github.com/user-attachments/assets/fad122e7-e4b0-4886-8c2e-b88a88bafde2" />
<img width="574" height="1280" alt="image" src="https://github.com/user-attachments/assets/3613f396-79d2-421b-86c3-e613d92cd967" />
<img width="574" height="1280" alt="image" src="https://github.com/user-attachments/assets/8f577754-a179-484f-8607-fe0fc1ece1f0" />
<img width="574" height="1280" alt="image" src="https://github.com/user-attachments/assets/5666e0f0-e01f-460d-a891-80c5ce382db1" />

## Auteur
Ait Hmad Oussama
