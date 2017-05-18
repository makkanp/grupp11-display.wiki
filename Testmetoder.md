
# Software Testing:
- Möter kraven som styrde designen och utvecklingen
- Svarar korrekt på alla typer av inputs
- Utför sina funktioner inom en acceptabel tid
- Är tillräckligt användbar
- Innan testning sker behövs bra koll på arkitekturen 

# Testing Levels: 
- Unit testing: Refererar till tester som verifierar funktionaliteten på en del av koden, gjord på klassnivå. Innehåller minimalt med kod, såsom konstruktorer och destruktorer.
- Integration Testing: Sker efter unit testing  och fungerar genom att exponera defekter i gränssnittet och samverkan mellan integrerade komponenter. Mjukvarumoduler blir kombinerade och testade i grupp. Sker innan validation testing.
- Validation testing: Valideringstestning säkerställer att produkten faktiskt uppfyller kundens behov. Det kan också definieras som att visa att produkten uppfyller sin avsedda användning när den blir utförd i lämplig miljö. Kan demonstreras genom att använda V-modellen, bygger vi rätt produkt? (Se bild nedan)
- System testing:  Testar ett helt integrerat system för att verifiera att systemet uppfyller sina krav. Att en användare verkligen kan gå in och skriva ett meddelande som syns på skärmen. 

- User Acceptance Testing: Tester där slutanvändaren deltar i att testa produkten för att validera produkten mot deras krav.

V-MODELLEN
![V modellen](https://github.com/makkanp/grupp11-display/blob/master/wiki/images/f78145012737209557f40dd43a309d65.jpg) 

### Planerade mjukvarutester:
- Unit tester: Varje medlem testar sin kod lokalt så gott det går, för detta krävs inga specifikationer. Vid mer komplex kod krävs det Junit tester alternativt php motsvarande.

- Integration Tester: Efter koden mergats, 
1. Kan koden kompileras?
2. Rätt namn på metoder?
3. Fungerar databasen ihop med integrationlagret? 

- Validation Testing: 
1. Genomför produkten grundfunktionen att visa text på skärmen?
2. Genomför produkten grundfunktionen att använda internet för att byta text på skärmen?
3. Genomför produkten grundfunktionen att texten anpassar sig till storleken på skärmen?
4. Genomför produkten grundfunktionen att kunna ta bort ett meddelande?
5. Har ett meddelande kommit till databasen och sparats?

- System Testing:
1. Postas meddelandet när knappen trycks?
2. Fungerar mjukvara och hårdvara tillsammans?
3. Passar skärmen till hemsidan?

- User Acceptance Testing:
1. Förstår kunden hur produkten skall användas?