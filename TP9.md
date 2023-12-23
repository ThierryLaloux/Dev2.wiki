- classe Fraction implémenter :

https://github.com/ThierryLaloux/Dev2/blob/main/tp9_Fraction.py
- code de test unitaire de Fractions :

https://github.com/ThierryLaloux/Dev2/blob/main/tp9_test_Fraction.py
- tableur excel des test unitaire : 

PS : Erreur dans la ligne 17-18, normalement c'est "0/1"

https://github.com/ThierryLaloux/Dev2/blob/main/tableau_valeurs_tests_fraction.xlsx
- Commentaire sur le code-coverage : 

Le test du code-coverage à détecter un taux de ligne couverte de 96% pour tp9_test_Fraction.py et un taux de 78% pour tp9_Fraction.py .

Le pourcentage représente la proportion de lignes de code qui sont couverts par les tests unitaire.

Dans le cas de tp9_Fraction.py, c'est principalement les return qui ne sont pas couvert par les tests unitaires.

Et pour tp9_test_Fraction.py, le assertEqual dans le cas où proper_fraction de text_as_mixed_fraction est zero