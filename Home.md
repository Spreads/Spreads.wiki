Welcome to the Spreads wiki!


TODO




#### PRERELEASE flag

In many cases we use PRERELEASE conditional compilation flag to add assertions. However, this degrades performance quite noticeably on hot paths. E.g. in SeriesNestedMap test the difference is 18 Mops with the flag and 31.5 without.