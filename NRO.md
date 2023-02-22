
> Dans ce module, vous pouvez gérer les Éligibilités


# Test Eligibilité Echecs
  
  ## Echecs
   
  ### Obtenir toutes les Echecs:

  | Route  | Method |
  |------ |-----|
  | api/v1/eligibilite/echecs/datatables | GET \| POST |

  *Exemple de réponse* :


  ```json
  [
       {
            "commandes_pro_id": "2000",
            "created_at": "2023-02-09 15:26:25",
            "date_creation_commande": "2023-01-14 19:56:22",
            "contact_nom": "Maurice",
            "contact_prenom": "Besnard",
            "contact_societe": "Alphonse de la Aubry",
            "contact_tel": "+33 3 73 28 14 61",
            "date_livraison_souhaitee": "2023-02-14 13:40:33",
            "typologie_immeuble": "12",
            "type_liaison": "Itaque.",
            "jeton": "00000X00011 - 7509",
            "nro_name": "BAS33",
            "id_commande_oc": "HgGbkFTdVvzt6jQhqX",
            "previsite": 0,
            "grand_compte": "1",
            "ws_first_connect_ok": null,
            "commandes_pro_state_name": "Production DE Op\u00e9rationnel"
        },
  ]
  ```


  ### Recherche a Echecs :

  >>>
  en cas de recherche, utiliser la même route précedente avec les paramètres du "body" suivant
  >>>

  *example* :

  ```json
  {
   "commandes_pro_state":"3",
   "contact":"0702558750",
   "contact_societe":"cj",
   "contact_tel":"ijdjd",
   "created_at":"10-02-2023",
   "date_creation_commande":"09-02-2023",
   "date_livraison_souhaitee":"04-01-2023",
   "grand_compte":"1",
   "id_commande_oc":"d",
   "jeton":"ee",
   "nro_name":"e"
 }
  ```

  ## Echecs à réalisés
  
  | Route  | Method |
  |------ |-----|
  | /api/v1/motifs-annulation-rdv | POST |

  *Example (body)* :

 ``` json
  {
   "name": "test",
   "code": 2312,
   "_token": "ddsde454df4343d"
  }
 ```
  *Example (response)* :

  ``` json
  {
   "id":133,
   "name":"df",
   "created_at":{
      "date":"2023-02-20 15:00:39.000000",
      "timezone_type":3,
      "timezone":"Africa\/Casablanca"
   },
   "updated_at":{
      "date":"2023-02-20 15:00:39.000000",
      "timezone_type":3,
      "timezone":"Africa\/Casablanca"
   }
  }
 ```
  ### Modifie NRO
  | Route  | Method |
  |------ |-----|
  | PUT api/v1/nros/:id | PUT |

  *Example (body)* :

  ``` json
  {
    "id": 133,
    "_token": "ddsde454df4343d"
    "name": "test",
  }
  ```

  *Example (Response)* :

   ``` json
  {
   "id":133,
   "name":"test",
   "created_at":{
      "date":"2023-02-20 15:00:39.000000",
      "timezone_type":3,
      "timezone":"Africa\/Casablanca"
    },
   "updated_at":{
      "date":"2023-02-20 15:00:39.000000",
      "timezone_type":3,
      "timezone":"Africa\/Casablanca"
    }
}
  ```
