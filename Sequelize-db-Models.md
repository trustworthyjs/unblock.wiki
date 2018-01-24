# Models
### User (already in db)
### Data
* wcVerbs : `Sequelize.JSON`
* wcNouns: `Sequelize.JSON`
* wcTopics: `Sequelize.JSON`
* wcPeople: `Sequelize.JSON`
* entities: `Sequelize.JSON`
* tones: `Sequelize.JSON`
* personality: `Sequelize.JSON`
* needs: `Sequelize.JSON`
* value: `Sequelize.JSON`
* userId (created by association)
* may need a getter method for parsing data into thunk
### Entry
* title: default day / time and user can edit
* content: `TEXT`
* mode: `Sequelize.ENUM` enumerated values 'freeWrite', 'mindfulJournal', 'custom'
### Notebook
* title: default to id / user can edit
* cover: ENUM 
### Highlights

# Associations
* `Notebook.hasMany(Entry)`
* `Entry.belongsTo(Notebook)`
* `User.hasMany(Notebook)`
* `User.hasOne(Data)`
* `Data.belongsTo(User)`
* do we need `Entry.belongsTo(User)`?