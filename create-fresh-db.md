how to have a fresh db:
- 	run migrator
- 	copy created db in db holder project and set copy to output to true
- 	run db populator to fill data into database
- 	copy filled database to db holder project
- 	make sure projects needing db are refrencing db holder project.