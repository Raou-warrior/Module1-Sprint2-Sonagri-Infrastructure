  ----------------------------------------------------------------------------------------------------------
  **Dossier/fichier**   **Propriétaire**   **Groupe**   **Droits**   **Justification**        **Résultat**
  --------------------- ------------------ ------------ ------------ ------------------------ --------------
  public                root               users        2775         (Lecture pour tous,      ça marche
                                                                     écriture pour le groupe) 

  dev                   root               dev          2770         (Réservé aux             ça marche
                                                                     développeurs)            

  admin                 root               admin        2770         (Réservé aux             ça marche
                                                                     administrateurs)         

  direction             root               admin        2750         (Lecture seule pour le   ça marche
                                                                     groupe, invisible aux    
                                                                     autres)                  

  mdp-initiaux.csv      root               root         600          Créer d'abord le fichier Ça marche
                                                                     /root/mdp-initiaux.mdp   
                                                                     (root uniquement)        

  scripts               root               admin        2750         (Scripts non modifiables ça marche
                                                                     par les utilisateurs)    
  ----------------------------------------------------------------------------------------------------------

**Matrice des droits**

**Test de chaque combinaison**

  -------------------------------------------------------------------------
  Groupe         Dossier         Lire           Écrire       Entrer
  -------------- --------------- -------------- ------------ --------------
  **users**      **public**      **Oui**        **Oui**      **Oui**

  **users**      **dev**         **Non**        **Non**      **Non**

  **users**      **admin**       **Non**        **Non**      **Non**

  **users**      **direction**   **Non**        **Non**      **Non**

  **dev**        **public**      **Oui**        **Non**      **Oui**

  **dev**        **dev**         **Oui**        **Oui**      **Oui**

  **dev**        **admin**       **Non**        **Non**      **Non**

  **dev**        **direction**   **Non**        **Non**      **Non**

  **admin**      **public**      **Oui**        **Non**      **Oui**

  **admin**      **dev**         **Non**        **Non**      **Non**

  **admin**      **admin**       **Oui**        **Oui**      **Oui**

  **admin**      **direction**   **Oui**        **Non**      **Oui**
  -------------------------------------------------------------------------
