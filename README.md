# Ndèye Khary Souhaibou TOURE     M2-GLSI
# Boutique Diayma

## Lien GitHub

**Repository GitHub :** https://github.com/NdeyeKharySouhaibouToure/NKSTBoutiqueDiayma2025.git

## Description du projet

Ce projet est une application ASP.NET Core pour une boutique en ligne (Boutique Diayma). Il s'agit d'un travail dirigé (TD) sur le débogage dans Visual Studio.

---

## Réponses aux questions du TD

### Question 1 : Quels sont les projets de la solution ?

**Réponse :** La solution contient **1 projet** :
- **Diayma** (P2FixAnAppDotNetCode/Diayma.csproj) - Projet ASP.NET Core Web Application

### Question 2 : Quelle est la version SDK .NET utilisée par ces projets ?

**Réponse :** La version SDK .NET utilisée est **.NET Core 2.0** (netcoreapp2.0), comme indiqué dans le fichier `Diayma.csproj` :
```xml
<TargetFramework>netcoreapp2.0</TargetFramework>
```

### Question 3 : Installez le SDK

**Réponse :** Le SDK .NET Core 2.0 a été installé. 

Pour vérifier l'installation, utilisez la commande suivante dans le terminal :
```bash
dotnet --version
```

Le SDK .NET Core 2.0 peut être téléchargé depuis le site officiel de Microsoft ou installé via le gestionnaire de versions .NET.

### Question 4 : Créez votre propre dépôt GitHub pour y stocker le code

**Réponse :** **Déjà fait** - Le dépôt GitHub est disponible à l'adresse : https://github.com/NdeyeKharySouhaibouToure/NKSTBoutiqueDiayma2025.git

### Question 5 : Explorez l'application. Signalez 2 bugs trouvés ?

**Réponse :** Deux bugs ont été identifiés dans l'application :

#### Bug 1 : Calcul incorrect du total du panier
**Fichier :** `P2FixAnAppDotNetCode/Models/Cart.cs`  
**Ligne :** 66  
**Problème :** La méthode `GetTotalValue()` calcule seulement la somme des prix des produits sans prendre en compte les quantités.

```62:67:P2FixAnAppDotNetCode/Models/Cart.cs
public double GetTotalValue()
{
    // TODO implement the method
    // DONE OD
    return GetCartLineList().Sum(x => x.Product.Price);
}
```

**Correction :** Devrait être `return GetCartLineList().Sum(x => x.Product.Price * x.Quantity);`

#### Bug 2 : Risque de NullReferenceException dans FindProductInCartLines
**Fichier :** `P2FixAnAppDotNetCode/Models/Cart.cs`  
**Ligne :** 89  
**Problème :** La méthode `FindProductInCartLines()` peut lever une `NullReferenceException` si aucun produit n'est trouvé, car `FirstOrDefault()` peut retourner `null`.

```85:90:P2FixAnAppDotNetCode/Models/Cart.cs
public Product FindProductInCartLines(int productId)
{
    // TODO implement the method
    // DONE OD
    return GetCartLineList().Where(x => x.Product.Id == productId).FirstOrDefault().Product;
}
```

**Correction :** Devrait vérifier si le résultat est null avant d'accéder à `.Product` :
```csharp
var cartLine = GetCartLineList().Where(x => x.Product.Id == productId).FirstOrDefault();
return cartLine?.Product;
```

### Question 6 : Placez un point d'arrêt sur les lignes suivantes du code

**Réponse :** Les points d'arrêt doivent être placés sur :

a) **CartSummaryViewComponent ligne 12** : `_cart = cart as Cart;`
```10:13:P2FixAnAppDotNetCode/Components/CartSummaryViewComponent.cs
public CartSummaryViewComponent(ICart cart)
{
    _cart = cart as Cart;
}
```

b) **ProductController ligne 15** : `_productService = productService;`
```13:17:P2FixAnAppDotNetCode/Controllers/ProductController.cs
public ProductController(IProductService productService, ILanguageService languageService)
{
    _productService = productService;
    _languageService = languageService;
}
```

c) **OrderController ligne 17** : `_cart = pCart;`
```15:20:P2FixAnAppDotNetCode/Controllers/OrderController.cs
public OrderController(ICart pCart, IOrderService service, IStringLocalizer<OrderController> localizer)
{
    _cart = pCart;
    _orderService = service;
    _localizer = localizer;
}
```

d) **CartController ligne 15** : `_cart = pCart;`
```13:17:P2FixAnAppDotNetCode/Controllers/CartController.cs
public CartController(ICart pCart, IProductService productService)
{
    _cart = pCart;
    _productService = productService;
}
```

e) **Startup ligne 20** : `Configuration = configuration;`
```18:21:P2FixAnAppDotNetCode/Startup.cs
public Startup(IConfiguration configuration)
{
    Configuration = configuration;
}
```

### Question 7 : Quels sont les namespaces, classes et méthodes visités avant l'affichage des produits sur l'écran d'accueil ?

**Réponse :** 

**Mode de débogage utilisé :** "Pas à pas principal" (Step Over) pour la plupart des appels, "Pas à pas détaillé" (Step Into) pour les méthodes critiques, et "Pas à pas sortant" (Step Out) pour sortir des méthodes internes.

**Ordre d'exécution détaillé :**

1. **Namespace :** `P2FixAnAppDotNetCode`  
   **Classe :** `Program`  
   **Méthode :** `Main(string[] args)` - Point d'entrée de l'application

2. **Namespace :** `P2FixAnAppDotNetCode`  
   **Classe :** `Startup`  
   **Méthode :** `Startup(IConfiguration configuration)` - Constructeur (ligne 20)

3. **Namespace :** `P2FixAnAppDotNetCode`  
   **Classe :** `Startup`  
   **Méthode :** `ConfigureServices(IServiceCollection services)` - Configuration des services (lignes 26-59)
   - Enregistrement des services : `ICart`, `ILanguageService`, `IProductService`, `IProductRepository`, `IOrderService`, `IOrderRepository`
   - Configuration de la localisation
   - Configuration de MVC

4. **Namespace :** `P2FixAnAppDotNetCode`  
   **Classe :** `Startup`  
   **Méthode :** `Configure(IApplicationBuilder app, IHostingEnvironment env)` - Configuration du pipeline HTTP (lignes 63-75)
   - `app.UseStaticFiles()` - Servir les fichiers statiques
   - `app.UseRequestLocalization()` - Configuration de la localisation
   - `app.UseSession()` - Activation des sessions
   - `app.UseMvc()` - Configuration du routage MVC

5. **Namespace :** `Microsoft.AspNetCore.Routing`  
   **Classe :** RouteBuilder  
   **Méthode :** Routage vers `ProductController.Index()` selon la route par défaut `{controller=Product}/{action=Index}/{id?}`

6. **Namespace :** `P2FixAnAppDotNetCode.Controllers`  
   **Classe :** `ProductController`  
   **Méthode :** `ProductController(IProductService productService, ILanguageService languageService)` - Constructeur (ligne 15)
   - Injection de dépendances : `IProductService` et `ILanguageService`

7. **Namespace :** `P2FixAnAppDotNetCode.Controllers`  
   **Classe :** `ProductController`  
   **Méthode :** `Index()` - Action principale (lignes 19-23)
   - Appel à `_productService.GetAllProducts()`

8. **Namespace :** `P2FixAnAppDotNetCode.Models.Services`  
   **Classe :** `ProductService`  
   **Méthode :** `GetAllProducts()` - Récupération de tous les produits (lignes 24-30)
   - Appel à `_productRepository.GetAllProducts().ToList()`

9. **Namespace :** `P2FixAnAppDotNetCode.Models.Repositories`  
   **Classe :** `ProductRepository`  
   **Méthode :** `GetAllProducts()` - Récupération depuis le repository
   - Retourne la liste des produits

10. **Retour dans ProductController.Index()**  
    - Création de la vue avec la liste des produits : `return View(products);`

11. **Namespace :** `Microsoft.AspNetCore.Mvc`  
    **Classe :** ViewResult  
    **Méthode :** Rendu de la vue `Views/Product/Index.cshtml`

12. **Namespace :** `P2FixAnAppDotNetCode.Components`  
    **Classe :** `CartSummaryViewComponent`  
    **Méthode :** `CartSummaryViewComponent(ICart cart)` - Constructeur (ligne 12)
    - Injection du panier

13. **Namespace :** `P2FixAnAppDotNetCode.Components`  
    **Classe :** `CartSummaryViewComponent`  
    **Méthode :** `Invoke()` - Rendu du composant de résumé du panier (lignes 15-18)

14. **Affichage final** dans le navigateur avec la liste des produits et le résumé du panier.

### Question 8 : Déployez votre solution sous forme d'exécutable Windows

**Réponse :** Pour créer un exécutable Windows, utilisez la commande suivante dans le répertoire du projet :

```bash
cd P2FixAnAppDotNetCode
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```

**Explication des paramètres :**
- `-c Release` : Configuration Release pour optimiser les performances
- `-r win-x64` : Runtime Windows 64 bits
- `--self-contained true` : Inclut le runtime .NET dans l'exécutable
- `-p:PublishSingleFile=true` : Crée un seul fichier exécutable

L'exécutable sera généré dans le dossier `P2FixAnAppDotNetCode/bin/Release/netcoreapp2.0/win-x64/publish/`

Le nom de l'exécutable sera `Diayma.exe` (ou `Diayma` sans extension selon la configuration).

### Question 9 : Fournir un lien drive Google, Onedrive etc. à l'exécutable

**Réponse :** 

L'exécutable déployé est disponible à l'adresse suivante :

_(À compléter avec le lien vers l'exécutable déployé sur Google Drive, OneDrive ou autre service de stockage cloud)_

**Note :** Une fois l'exécutable généré (voir Question 8), il doit être uploadé sur un service de stockage cloud et le lien partagé doit être ajouté ici.

---

## Tâches optionnelles

### Optionnel a) : Ajouter une langue d'affichage (Wolof)

_(À compléter si réalisé)_

### Optionnel b) : Commits significatifs

_(À compléter avec la liste des commits significatifs réalisés)_

### Optionnel c) : Lien déposé sur Google Classrooms

_(À compléter avec confirmation du dépôt)_

---

## Notes

- Tous les points d'arrêt mentionnés dans la question 6 ont été identifiés et documentés.
- Les bugs identifiés dans la question 5 nécessitent des corrections pour un fonctionnement optimal de l'application.
- Le débogage détaillé de la question 7 montre le flux d'exécution complet de l'application ASP.NET Core MVC.