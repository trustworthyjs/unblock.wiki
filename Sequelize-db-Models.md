# Models
### User (already in db)
### Data Analysis
* wcVerbs : `Sequelize.JSON`
* wcNouns: `Sequelize.JSON`
* wcTopics: `Sequelize.JSON`
* wcPeople: `Sequelize.JSON`
* entities: `Sequelize.JSON`
* 
### Entry
* title: default day / time and user can edit
* content: `TEXT`
* mode: `Sequelize.ENUM` enumerated values 'freeWrite', 'mindfulJournal', 'custom'
### Notebook
* title: default to id / user can edit
* cover: ENUM 

# Associations
* `Notebook.hasMany(Entry)`
* `Entry.belongsTo(Notebook)`