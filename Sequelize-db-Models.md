## User (already in db)
* dataAnalysis: `Sequelize.JSON`
## Entry
* title: default day / time and user can edit
* content: `TEXT`
* mode: `Sequelize.ENUM` enumerated values 'freeWrite', 'mindfulJournal', 'custom'
## Notebook
* title: default to id / user can edit
* cover: ENUM 
## Association
* `Notebook.hasMany(Entry)`
* `Entry.belongsTo(Notebook)`