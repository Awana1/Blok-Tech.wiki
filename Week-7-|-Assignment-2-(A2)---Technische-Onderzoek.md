# Assignment 2 (A2) - Technische Onderzoek

Azam Awan | Klas: Project-Tech-2

## User Authentication (passport.js)

### Bronnen


## Password Hashing
Als webdeveloper wordt er naar diverse aspecten gekeken bij het beheren van gebruikers account systemen. Een van de belangrijkste aspect van een gebruikers account systeem is hoe gebruikerswachtwoorden worden beschermd. Databases van gebruikersaccounts worden vaak gehackt, Het is hierdoor cruciaal om de wachtwoorden van de gebruikers te beschermen indien er ooit een hack plaats vindt. 

De beste manier om wachtwoorden te beschermen, is door gebruik te maken van versleutelen en hashen. 

NodeJs biedt diverse modules voor het versleutelen en hashen van gevoelige informatie zoals wachtwoorden. De Bcrypt module is een handige NPM module om te hashen en te vergelijken. 

### Aanmaken van hash password

```javascript
      bcrypt.genSalt(10, (err, salt) => {
          bcrypt.hash(newUser.password, salt, (err, hash) => {
            if (err) throw err;
            newUser.password = hash;
            newUser
              .save()
              .then(user => {
                req.flash(
                  'success_msg',
                  'Dank u wel voor het registreren. U kunt nu inloggen.'
                );
                res.redirect('/users/login');
              })
              .catch(err => console.log(err));
          });
        });
```

### Wachtwoorden vergelijken bij het inloggen

```javascript
        bcrypt.compare(password, user.password, (err, isMatch) => {
          if (err) throw err;
          if (isMatch) {
            return done(null, user);
          } else {
            return done(null, false, { message: 'Wachtwoord incorrect.' });
          }
        });
      });
```

### Bronnen

https://crackstation.net/hashing-security.htm#attacks
https://codeforgeek.com/password-hashing-nodejs/


## App deployment (Heroku)

Heroku biedt de mogelijkheid om verbinding te maken met een GitHub repository. In dit geval heb ik gebruik gemaakt van mijn huidige repository voor project tech. dit gaat heel eenvoudig via Heroku, je klikt op 'connect with GitHub', vervolgens wordt je verwezen naar GitHub, op GitHub geef je aan dat je Heroku toestemming geeft om verbinding te maken met een repository naar keuze. 

Vervolgens kies je een branch om te deployen. Ik heb in dit geval voor mijn master branch gekozen omdat ik mijn final versie graag live wil hebben. Heroku biedt ook de optie voor automatische deploys zodra er een wijziging plaats vind in de gekozen branch. 

### Bronnen
https://www.freecodecamp.org/news/how-to-deploy-a-nodejs-app-to-heroku-from-github-without-installing-heroku-on-your-machine-433bec770efe/