- Search with regular expression and back reference

	:%s/ k\([^ ]*\);/ k\1 = @"\1";