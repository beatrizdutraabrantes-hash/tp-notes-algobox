<?xml version="1.0" encoding="UTF-8"?>
<Algo>
    <description texte="Gestion des notes" courant=""/>
    <fonction fctcode="" fctetat="inactif"/>
    <repere repetat="inactif" repcode="-10#10#-10#10#2#2"/>
    <item algoitem="VARIABLES" code="100#declarationsvariables">
        <item algoitem="notes EST_DU_TYPE LISTE" code="1#LISTE#notes"/>
        <item algoitem="n EST_DU_TYPE NOMBRE" code="1#NOMBRE#n"/>
        <item algoitem="i EST_DU_TYPE NOMBRE" code="1#NOMBRE#i"/>
        <item algoitem="somme EST_DU_TYPE NOMBRE" code="1#NOMBRE#somme"/>
        <item algoitem="moyenne EST_DU_TYPE NOMBRE" code="1#NOMBRE#moyenne"/>
        <item algoitem="mini EST_DU_TYPE NOMBRE" code="1#NOMBRE#mini"/>
        <item algoitem="maxi EST_DU_TYPE NOMBRE" code="1#NOMBRE#maxi"/>
        <item algoitem="admis EST_DU_TYPE NOMBRE" code="1#NOMBRE#admis"/>
        <item algoitem="note EST_DU_TYPE NOMBRE" code="1#NOMBRE#note"/>
    </item>
    <item algoitem="DEBUT_ALGORITHME" code="101#debutalgo">
        <item algoitem="AFFICHER &quot;Combien de notes ?&quot;" code="4#Combien de notes ?#1"/>
        <item algoitem="LIRE n" code="2#n#pasliste"/>
        <item algoitem="TANT_QUE (n&lt;1) FAIRE" code="15#n&lt;1">
            <item algoitem="DEBUT_TANT_QUE" code="16#debuttantque"/>
            <item algoitem="AFFICHER &quot;Il faut au moins 1 note. Recommencez :&quot;" code="4#Il faut au moins 1 note. Recommencez :#1"/>
            <item algoitem="LIRE n" code="2#n#pasliste"/>
            <item algoitem="FIN_TANT_QUE" code="17#fintantque"/>
        </item>
        <item algoitem="POUR i ALLANT_DE 1 A n" code="12#i#1#n">
            <item algoitem="DEBUT_POUR" code="13#debutpour"/>
            <item algoitem="AFFICHER &quot;Saisissez une note entre 0 et 20&quot;" code="4#Saisissez une note entre 0 et 20#1"/>
            <item algoitem="LIRE note" code="2#note#pasliste"/>
            <item algoitem="TANT_QUE (note&lt;0 OU note&gt;20) FAIRE" code="15#note&lt;0 OU note&gt;20">
                <item algoitem="DEBUT_TANT_QUE" code="16#debuttantque"/>
                <item algoitem="AFFICHER &quot;Note invalide, recommencez :&quot;" code="4#Note invalide, recommencez :#1"/>
                <item algoitem="LIRE note" code="2#note#pasliste"/>
                <item algoitem="FIN_TANT_QUE" code="17#fintantque"/>
            </item>
            <item algoitem="notes[i] PREND_LA_VALEUR note" code="5#notes#note#i"/>
            <item algoitem="FIN_POUR" code="14#finpour"/>
        </item>
        <item algoitem="somme PREND_LA_VALEUR 0" code="5#somme#0#pasliste"/>
        <item algoitem="POUR i ALLANT_DE 1 A n" code="12#i#1#n">
            <item algoitem="DEBUT_POUR" code="13#debutpour"/>
            <item algoitem="somme PREND_LA_VALEUR somme+notes[i]" code="5#somme#somme+notes[i]#pasliste"/>
            <item algoitem="FIN_POUR" code="14#finpour"/>
        </item>
        <item algoitem="moyenne PREND_LA_VALEUR somme/n" code="5#moyenne#somme/n#pasliste"/>
        <item algoitem="AFFICHER &quot;Moyenne : &quot;" code="4#Moyenne : #0"/>
        <item algoitem="AFFICHER moyenne" code="3#moyenne#1#pasliste"/>
        <item algoitem="mini PREND_LA_VALEUR notes[1]" code="5#mini#notes[1]#pasliste"/>
        <item algoitem="maxi PREND_LA_VALEUR notes[1]" code="5#maxi#notes[1]#pasliste"/>
        <item algoitem="POUR i ALLANT_DE 1 A n" code="12#i#1#n">
            <item algoitem="DEBUT_POUR" code="13#debutpour"/>
            <item algoitem="SI (notes[i]&lt;mini) ALORS" code="6#notes[i]&lt;mini">
                <item algoitem="DEBUT_SI" code="7#debutsi"/>
                <item algoitem="mini PREND_LA_VALEUR notes[i]" code="5#mini#notes[i]#pasliste"/>
                <item algoitem="FIN_SI" code="8#finsi"/>
            </item>
            <item algoitem="SI (notes[i]&gt;maxi) ALORS" code="6#notes[i]&gt;maxi">
                <item algoitem="DEBUT_SI" code="7#debutsi"/>
                <item algoitem="maxi PREND_LA_VALEUR notes[i]" code="5#maxi#notes[i]#pasliste"/>
                <item algoitem="FIN_SI" code="8#finsi"/>
            </item>
            <item algoitem="FIN_POUR" code="14#finpour"/>
        </item>
        <item algoitem="AFFICHER &quot;Note minimale : &quot;" code="4#Note minimale : #0"/>
        <item algoitem="AFFICHER mini" code="3#mini#1#pasliste"/>
        <item algoitem="AFFICHER &quot;Note maximale : &quot;" code="4#Note maximale : #0"/>
        <item algoitem="AFFICHER maxi" code="3#maxi#1#pasliste"/>
        <item algoitem="admis PREND_LA_VALEUR 0" code="5#admis#0#pasliste"/>
        <item algoitem="POUR i ALLANT_DE 1 A n" code="12#i#1#n">
            <item algoitem="DEBUT_POUR" code="13#debutpour"/>
            <item algoitem="SI (notes[i]&gt;=10) ALORS" code="6#notes[i]&gt;=10">
                <item algoitem="DEBUT_SI" code="7#debutsi"/>
                <item algoitem="admis PREND_LA_VALEUR admis+1" code="5#admis#admis+1#pasliste"/>
                <item algoitem="FIN_SI" code="8#finsi"/>
            </item>
            <item algoitem="FIN_POUR" code="14#finpour"/>
        </item>
        <item algoitem="AFFICHER &quot;Nombre de notes &gt;= 10 : &quot;" code="4#Nombre de notes &gt;= 10 : #0"/>
        <item algoitem="AFFICHER admis" code="3#admis#1#pasliste"/>
        <item algoitem="SI (moyenne&lt;10) ALORS" code="6#moyenne&lt;10">
            <item algoitem="DEBUT_SI" code="7#debutsi"/>
            <item algoitem="AFFICHER &quot;Resultat : non valide&quot;" code="4#Resultat : non valide#1"/>
            <item algoitem="FIN_SI" code="8#finsi"/>
        </item>
        <item algoitem="SI (moyenne&gt;=10 ET moyenne&lt;12) ALORS" code="6#moyenne&gt;=10 ET moyenne&lt;12">
            <item algoitem="DEBUT_SI" code="7#debutsi"/>
            <item algoitem="AFFICHER &quot;Resultat : valide&quot;" code="4#Resultat : valide#1"/>
            <item algoitem="FIN_SI" code="8#finsi"/>
        </item>
        <item algoitem="SI (moyenne&gt;=12 ET moyenne&lt;14) ALORS" code="6#moyenne&gt;=12 ET moyenne&lt;14">
            <item algoitem="DEBUT_SI" code="7#debutsi"/>
            <item algoitem="AFFICHER &quot;Mention : assez bien&quot;" code="4#Mention : assez bien#1"/>
            <item algoitem="FIN_SI" code="8#finsi"/>
        </item>
        <item algoitem="SI (moyenne&gt;=14 ET moyenne&lt;16) ALORS" code="6#moyenne&gt;=14 ET moyenne&lt;16">
            <item algoitem="DEBUT_SI" code="7#debutsi"/>
            <item algoitem="AFFICHER &quot;Mention : bien&quot;" code="4#Mention : bien#1"/>
            <item algoitem="FIN_SI" code="8#finsi"/>
        </item>
        <item algoitem="SI (moyenne&gt;=16) ALORS" code="6#moyenne&gt;=16">
            <item algoitem="DEBUT_SI" code="7#debutsi"/>
            <item algoitem="AFFICHER &quot;Mention : tres bien&quot;" code="4#Mention : tres bien#1"/>
            <item algoitem="FIN_SI" code="8#finsi"/>
        </item>
    </item>
    <item algoitem="FIN_ALGORITHME" code="102#finalgo"/>
</Algo>
