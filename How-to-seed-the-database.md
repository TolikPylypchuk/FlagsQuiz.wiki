Seeding the database is super easy. Just add countries to the array inside the `seed` method inside the `ua.edu.lnu.ami.flagsquiz.db.Database` class.

In order for the changes to have effect, you have to uninstall the app from the target device. That way SugarORM will create the database anew and it will be seeded.