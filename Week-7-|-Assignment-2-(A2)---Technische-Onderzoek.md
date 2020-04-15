# Assignment 2 (A2) - Technische Onderzoek

Azam Awan | Klas: Project-Tech-2

## User Authentication (passport.js)


Het enige doel van Passport is het verifiëren van verzoeken, wat het doet door middel van een uitbreidbare set plug-ins die bekend staan ​​als strategieën. 

```javascript
  passport.use(
    new LocalStrategy({ usernameField: 'email' }, (email, password, done) => {
      // gebruiker matchen
      User.findOne({
        email: email
      }).then(user => {
        if (!user) {
          // callback
          return done(null, false, { message: 'Ingevoerde email is niet geregistreerd.' });
        }

        // wachtwoord controleren met bcrypt
        // Bron: https://www.npmjs.com/package/bcryptjs
        bcrypt.compare(password, user.password, (err, isMatch) => {
          if (err) throw err;
          if (isMatch) {
            return done(null, user);
          } else {
            return done(null, false, { message: 'Wachtwoord incorrect.' });
          }
        });
      });
    })
```

### Bronnen
Hanson, J. (2019, 9 december). Npm: passport. Geraadpleegd op 15 april 2020, van https://www.npmjs.com/package/passport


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

Defuse Security. (2019, 5 mei). Secure Salted Password Hashing - How to do it Properly. Geraadpleegd op 15 april 2020, van https://crackstation.net/hashing-security.htm#attacks

S. (2019, 16 mei). Password Hashing in NodeJS - Codeforgeek. Geraadpleegd op 15 april 2020, van https://codeforgeek.com/password-hashing-nodejs/


## App deployment (Heroku)

Heroku biedt de mogelijkheid om verbinding te maken met een GitHub repository. In dit geval heb ik gebruik gemaakt van mijn huidige repository voor project tech. dit gaat heel eenvoudig via Heroku, je klikt op 'connect with GitHub', vervolgens wordt je verwezen naar GitHub, op GitHub geef je aan dat je Heroku toestemming geeft om verbinding te maken met een repository naar keuze. 

Vervolgens kies je een branch om te deployen. Ik heb in dit geval voor mijn master branch gekozen omdat ik mijn final versie graag live wil hebben. Heroku biedt ook de optie voor automatische deploys zodra er een wijziging plaats vind in de gekozen branch. 

### Bronnen
FreeCodeCamp. (2019, 12 juni). How to deploy a NodeJS app to Heroku from Github (without installing Heroku on your machine). Geraadpleegd op 15 april 2020, van https://www.freecodecamp.org/news/how-to-deploy-a-nodejs-app-to-heroku-from-github-without-installing-heroku-on-your-machine-433bec770efe/