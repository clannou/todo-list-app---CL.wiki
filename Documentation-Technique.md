**Dans cette documentation vous trouverez des informations pertinentes concernant le fonctionnement interne de cette application de TodoList et de son implémentation en terme de structuration de code.**

* **Prototypes**

Cette application utilise la manière de coder une architecture robuste la plus commune et adéquate en Javascript, à savoir les prototypes.
Cela nous permet de référencer des fonctions et méthodes profondément imbriquées dans notre code, pour que les actions soient accessibles par chaque partie de notre code base et que chaque instance des principaux objets hérite de leurs propriétés, car ils sont tous prototypes de ces objets.

Pour plus d'informations pertinentes et précises à propos des prototypes, n'hésitez pas à lire la [Documentation MDN](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Object_prototypes).

* **Architecture Modèle-Vue-Template (MVT) + Controller**

Cependant, comment organiser notre code de manière à rendre ce projet évolutif et facile à maintenir ?

La réponse repose dans une structure qui fait débat depuis longtemps, tant au sein de la communauté JS que du monde du développement d'applications dans son ensemble : Le patron MVT.

Cette organisation de code, adaptée tant aux petites qu'aux grandes structures de code source, permet de construire des applications suivant quelques principes :

 * Tout le contenu relatif au DOM, ce qui devra être affiché dans la structure principale de nos pages HTML, est le Template. Ainsi les variables correspondantes seront insérées dans nos pages HTML lorsque le Modèle l'aura décidé.
 * Le Modèle interagit avec la base de données. Sa mission est de chercher dans la base de donnée les items correspondant à une requête et de renvoyer une réponse facilement exploitable par le programme.
 * Toute la logique relative à notre contenu prendra place dans le Controller, c'est ce fichier qui implémentera les logiques et les réactions aux actions de l'utilisateur.
 * La Vue joue un rôle central dans un projet structuré en MVT : sa responsabilité est de recevoir une requête HTTP et d'y répondre de manière intelligible par le navigateur. 

Bien qu'il s'agisse d'une courte et vague description de l'architecture MVT, il faut surtout noter que ce patron est la pierre angulaire de la structure de notre application, ce qui lui permettra de rester parfaitement compréhensible, maintenable et évolutive.

* **Flux de données**

Suivant ce qui a été défini plus haut, nous pouvons comprendre quels sont les flux d'actions qui prennent places à l'intérieur de notre application.
Quand un utilisateur souhaite par exemple ajouter une tâche à la TodoList, il interagira avec la Vue et pressera la touche ENTER.
Ce faisant, le Controller recevra le libellé de la tâche, et demandera au Modèle de créer un nouvel item, ce qui mettra le Store à jour.

```js
// controller.js

Controller.prototype.addItem = function (title) {
		var self = this;

		if (title.trim() === '') {
			return;
		}

		self.model.create(title, function () {
			self.view.render('clearNewTodo');
			self._filter(true);
		});
	};
```

```js
// model.js

Model.prototype.create = function (title, callback) {
		title = title || '';
		callback = callback || function () {};

		var newItem = {
			title: title.trim(),
			completed: false
		};

		this.storage.save(newItem, callback);
	};
```

Après mise à jour du Store, le Controller demandera à la Vue de vider le champs d'entrée de la todo, car elle est à présent stockée dans le localStorage :

`self.view.render('clearNewTodo');`

Ensuite, le Controller appellera sa propre méthode `_filter` avec un argument égal à `true`, ce qui forcera une recréation des items de todo basée sur la route active.

```js
// controller.js

Controller.prototype._filter = function (force) {
		var activeRoute = this._activeRoute.charAt(0).toUpperCase() + this._activeRoute.substr(1);

		// Update the elements on the page, which change with each completed todo
		this._updateCount();

		// If the last active route isn't "All", or we're switching routes, we
		// re-create the todo item elements, calling:
		//   this.show[All|Active|Completed]();
		if (force || this._lastActiveRoute !== 'All' || this._lastActiveRoute !== activeRoute) {
			this['show' + activeRoute]();
		}

		this._lastActiveRoute = activeRoute;
	};
```

Cette fonction-objet appellera ensuite une des trois méthodes ayant pour but d'interpréter notre Vue :

```js
// controller.js

/**
	 * An event to fire on load. Will get all items and display them in the
	 * todo-list
	 */
	Controller.prototype.showAll = function () {
		var self = this;
		self.model.read(function (data) {
			self.view.render('showEntries', data);
		});
	};

	/**
	 * Renders all active tasks
	 */
	Controller.prototype.showActive = function () {
		var self = this;
		self.model.read({ completed: false }, function (data) {
			self.view.render('showEntries', data);
		});
	};

	/**
	 * Renders all completed tasks
	 */
	Controller.prototype.showCompleted = function () {
		var self = this;
		self.model.read({ completed: true }, function (data) {
			self.view.render('showEntries', data);
		});
	};
```

Regardons maintenant de plus prêt la Vue et imaginons que la fonction-objet `showAll` a été appelée.

Voici notre méthode `showEntries` de la Vue

```js
// view.js

showEntries: function () {
	self.$todoList.innerHTML = self.template.show(parameter);
},
```

La Vue demandera à notre Template de placer les données reçues comme un argument avec l'appel à la fonction dans notre page, et le Template
sait exactement où placer ces données : 

```js
// template.js

Template.prototype.show = function (data) {
		var i, l;
		var view = '';

		for (i = 0, l = data.length; i < l; i++) {
			var template = this.defaultTemplate;
			var completed = '';
			var checked = '';

			if (data[i].completed) {
				completed = 'completed';
				checked = 'checked';
			}

			template = template.replace('{{id}}', data[i].id);
			template = template.replace('{{title}}', escape(data[i].title));
			template = template.replace('{{completed}}', completed);
			template = template.replace('{{checked}}', checked);

			view = view + template;
		}

		return view;
	};
```

A présent l'utilisateur verra sa nouvelle tâche être ajoutée à la liste.

* **Tests**

En plus de l'architecture présentées dans cette documentation et utilisées par cette application, nous avons besoin de continuellement tester
ses fonctionnalités, afin que l'on soit alerté des erreurs quand on ajoute ou qu'on modifie d'un bout de code.

Tout les tests de cette application ont été écrit avec la libraire Jasmine.
Ces tests sont situés dans le dossier `test/`.

Voici un exemple de test ayant pour but de s'assurer que toutes les entrées soient montrées à l’utilisateur lorsque l'application est ouverte :

```js
it('should show entries on start-up', function () {
		var todo = [{title: 'my todo'}, {title: 'my todo 2', completed: true}];
		setUpModel([todo]);

		subject.setView('');

		expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);
		expect(view.render).toHaveBeenCalledWith('setFilter', '');
	});
```

Pour lancer ou ajouter des tests, vous aurez besoin d'utiliser un gestionnaire de paquets tel que npm ou yarn.

A la racine du projet, lancer :

`yarn install` ou `npm install`

Cette commande installera toutes les dépendances de Jasmine, vous permettant d'utiliser les fonctionnalités de test.

Pour lancer tous les tests, il suffit d'ouvrir le fichier `test/SpecRunner.html` dans n'importe quel navigateur.