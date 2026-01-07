M&A Suites Hotel - Application de gestion d'hôtel (PHP)
=====================================================

Caractéristiques principales
- Authentification par rôles : Administrateur, Superviseur, Caissier.
- Gestion clients : création, édition, suppression, listing.
- Réservations par catégorie : disponibilité par catégorie, statut (En attente, Confirmé, Annulé, Consommée), paiements multi-versements, montant payé/restant, modification des réservations.
- Locations (séjours) : affectation de chambre disponible, calcul des montants, modification de séjour, statut (En cours, Achevé).
- Arrivées du jour : visualisation des réservations du jour, affectation de chambre et création de séjour lié.
- Chambres : listing avec catégorie, prix, statut (Libre, Occupé, Maintenance), création/édition/suppression.
- Catégories : gestion des tarifs par catégorie (création/édition/suppression).
- Utilisateurs : création/édition, activation/désactivation, rôles.
- Paiements : page globale avec filtre par client, affichage des paiements, ajout depuis les réservations.
- Paramètres hôtel : nom, adresse, contact, TVA, logo, devise (F CFA), persistants et modifiables.
- Tableau de bord : métriques (CA jour, réservations actives, clients, chambres dispo), top chambres, graph revenus fictif.

Structure (principaux répertoires)
- public/index.php : front controller.
- app/Core : App, Config, Router, Request, Controller, View, Database.
- app/Controllers : Auth, Dashboard, Reservations, Stays, Arrivals, Customers, Rooms, Categories, Users, Payments, Settings.
- app/Models : User, Customer, RoomCategory, Room, Reservation, Stay, Payment (+ BaseModel).
- app/Services : AuthService, AvailabilityService, PricingService.
- app/Views : pages + layouts/main.php.
- routes/web.php : définitions des routes.
- database/migrations : 20251212_000001_init.sql, 20251212_000002_alter_tables.sql.

Points de configuration
- config/app.php : nom de l'hôtel, timezone, devise (F CFA).
- config/database.php ou .env : DSN, utilisateur, mot de passe.

Commandes utiles
- Lancer le serveur local : C:\xampp\php\php.exe -S localhost:8000 -t public
- Migrations : importer les fichiers SQL dans la base `hotelsoft`.
