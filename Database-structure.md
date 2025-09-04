# Data types
I will use these data types below. Note that they don't suggest anything about their size (like `int` doesn't necessarily mean a 32-bit integer).
- `str`
- `float`
- `int`
- `bool`
  - Booleans are actually stored as numbers in MySQL, where 0 is false and 1 is true.
- `enum()`
  - An enum is a set of possible values that the column can have.
  - In the actual database, just use the data type that the enum stores, e.g. an enum of `int` should be stored as a column of type `int`.
- `date`
  - Specifically refers to an ISO 8601 date (see below). Should be stored internally as an ordinary string.
- `color`
  - Specifically refers to a hex code with all letters lowercase e.g. "#abcdef". Should be stored internally as an ordinary string.

## ISO 8601
ISO 8601 is a standard defined to write timestamps. Its main advantage is that you can sort a list of such dates alphabetically and, because of the way it is written, it will come out sorted chronologically (excluding time zone). In short, the standard is
```
YYYY-mm-ddTHH:MM:SSZ
```
where
- YYYY is the year
- mm is the month
- dd is the day
- HH is the hour (24-hour clock)
- MM is the minute
- SS is the second
- Z is the timezone (Singapore's is `+08:00`)
- T is just the letter T.

# Databases
- Note that collations only apply to `str`s. If it's blank, that means it's either not a `str` or the collation is supposed to be `utf8mb4_unicode_520_ci`. For more information look at the "MySQL" wiki page.
- If there is no default value, then the "default" column will be empty. If it's null, it will be `NULL`. If it's an empty string, it will be `''`.
- TBC means something is to be confirmed.
## `users`
| Name           | Type  | Collation                                       | Default    | Key properties |
|----------------|-------|-------------------------------------------------|------------|----------------|
| `id`           | `int` |                                                 |            | PK, AI         |
| `email`        | `str` | `utf8mb4_bin`                                   |            | U              |
| `username`     | `str` | `utf8mb4_unicode_520_ci`                        |            |                |
| `tag`          | `str` | `utf8mb4_bin` or `utf8mb4_unicode_520_ci` (TBC) | `''`       |                |
| `points`       | `int` |                                                 | `0`        |                |
| `pfpLink`      | `str` | `utf8mb4_bin`                                   | `''` (TBC) |                |
| `notesVisited` | `int` |                                                 | `0`        |                |

## `notes`
| Name           | Type                                                                                                                             | Collation | Default | Key properties |
|----------------|----------------------------------------------------------------------------------------------------------------------------------|-----------|---------|----------------|
| `id`           | `int`                                                                                                                            |           |         | PK, AI         |
| `title`        | `str`                                                                                                                            |           |         |                |
| `description`  | `str`                                                                                                                            |           |         |                |
| `type`         | `enum('GoogleDocument', 'GoogleDriveFolder', 'GoogleSlides', 'JupyterNoteook', 'Image', 'Video', 'Quizlet', 'Notion', 'Others')` |           |         |                |
| `link`         | `str`                                                                                                                            |           |         |                |
| `topics`       | `str`                                                                                                                            |           | `''`    |                |
| `year`         | `enum(1, 2, 3, 4, 5, 6, 7)`                                                                                                      |           |         |                |
| `term`         | `enum(1, 2, 3, 4)`                                                                                                               |           | `1`     |                |
| `isFile`       | `bool`                                                                                                                           |           |         |                |
| `status`       | `enum(1, 2, 3)` (TBC)                                                                                                            |           | `1`     |                |
| `creationDate` | `date`                                                                                                                           |           |         |                |
| `visits`       | `int`                                                                                                                            |           | `0`     |                |

```sql
ALTER TABLE `notes` CHANGE `id` `id` INT(3) NOT NULL AUTO_INCREMENT, ADD PRIMARY KEY (`id`), CHANGE `title` `title` VARCHAR(63) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_520_ci NOT NULL, CHANGE `description` `description` VARCHAR(3239) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_520_ci NOT NULL, CHANGE `type` `type` VARCHAR(17) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_520_ci NOT NULL, CHANGE `link` `link` VARCHAR(131) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_520_ci NOT NULL, CHANGE `topics` `topics` VARCHAR(233) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_520_ci NOT NULL DEFAULT '', CHANGE `year` `year` INT(1) NOT NULL, CHANGE `term` `term` INT(1) NOT NULL DEFAULT '1', CHANGE `is_file` `is_file` VARCHAR(1) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_520_ci NOT NULL, CHANGE `status` `status` INT(1) NOT NULL DEFAULT '1', CHANGE `creation_time` `creation_time` VARCHAR(25) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_520_ci NOT NULL, CHANGE `visits` `visits` INT(6) NOT NULL DEFAULT '0';
```

## `comments`
| Name      | Type   | Collation | Default | Key properties       |
|-----------|--------|-----------|---------|----------------------|
| `id`      | `int`  |           |         | PK, AI               |
| `userId`  | `int`  |           |         | REFERENCES(users.id) |
| `noteId`  | `int`  |           |         | REFERENCES(notes.id) |
| `comment` | `str`  |           |         |                      |
| `time`    | `date` |           |         |                      |

## `notesCreators`
| Name     | Type  | Collation | Default | Key properties           |
|----------|-------|-----------|---------|--------------------------|
| `userId` | `int` |           |         | PK, REFERENCES(users.id) |
| `noteId` | `int` |           |         | PK, REFERENCES(notes.id) |

## `notesRatings`
| Name     | Type    | Collation | Default | Key properties           |
|----------|---------|-----------|---------|--------------------------|
| `userId` | `int`   |           |         | PK, REFERENCES(users.id) |
| `noteId` | `int`   |           |         | PK, REFERENCES(notes.id) |
| `rating` | `float` |           | (TBC)   |                          |

## `notesSubjects`
| Name      | Type          | Collation | Default | Key properties           |
|-----------|---------------|-----------|---------|--------------------------|
| `noteId`  | `int`         |           |         | PK, REFERENCES(notes.id) |
| `subject` | `SubjectEnum` |           |         |                          |

where `SubjectEnum` is of type
```
enum('SecCID', 'SecArt', 'SecAppreciationOfChineseCulture', 'SecMusic', 'SecDigitalLiteracy', 'SecConversationalMalay', 'SecFoodAndConsumerEducation', 'SecPhysicalEducation', 'SecMathematics', 'SecBiology', 'SecBiologyTalent', 'SecChemistry', 'SecChemistryTalent', 'SecPhysics', 'SecPhysicsTalent', 'SecComputing', 'SecEnglishLanguage', 'SecEnglishLiterature', 'SecHigherChineseLanguage', 'SecChineseLiterature', 'SecGeography', 'SecHistory', 'SecSingaporeStudies', 'SecBiculturalStudies', 'JCChinaStudiesInChineseH2', 'JCChineseLanguageAndLiteratureH2', 'JCEnglishLiteratureH1', 'JCEnglishLiteratureH2', 'JCEconomicsH1', 'JCEconomicsH2', 'JCGeographyH2', 'JCHistoryH2', 'JCTranslationH2', 'JCBiologyH2', 'JCComputingH2', 'JCChemistryH1', 'JCChemistryH2', 'JCChemistryH3', 'JCFurtherMathematicsH2', 'JCPhysicsH2', 'JCPhysicsH3', 'JCMathematicsH1', 'JCMathematicsH2', 'JCMathematicsH3', 'JCGeneralPaperH1', 'JCMotherTongueH1', 'JCProjectWorkH1', 'OtherSubject', 'NonAcademic')
```

If migrating the database using `db_migrator.ts`, some subjects may be `'Invalid'`. `'Invalid'` is not a valid value and it indicates that the subject conversion failed and the correct subject has to be manually assigned based on the contents of the note.

## `readingLists`
| Name     | Type  | Collation | Default | Key properties       |
|----------|-------|-----------|---------|----------------------|
| `id`     | `int` |           |         | PK, AI               |
| `userId` | `int` |           |         | REFERENCES(users.id) |
| `name`   | `str` |           |         |                      |

## `notesLists`
| Name     | Type  | Collation | Default | Key properties              |
|----------|-------|-----------|---------|-----------------------------|
| `id`     | `int` |           |         | PK, AI                      |
| `noteId` | `int` |           |         | REFERENCES(notes.id)        |
| `listId` | `int` |           |         | REFERENCES(readingLists.id) |

## `lastUploadTimes`
| Name     | Type   | Collation | Default | Key properties           |
|----------|--------|-----------|---------|--------------------------|
| `userId` | `int`  |           |         | PK, REFERENCES(users.id) |
| `time`   | `date` |           |         |                          |

## `canvasPixels`
Despite what it looks like, the original table did not actually store the history of the canvas. Old pixels were overwritten when new ones were stored. Thus the `time` field will not be carried over to the new database.

| Name     | Type    | Collation     | Default | Key properties       |
|----------|---------|---------------|---------|----------------------|
| `x`      | `int`   |               |         | PK                   |
| `y`      | `int`   |               |         | PK                   |
| `userId` | `int`   |               |         | REFERENCES(users.id) |
| `color`  | `color` | `utf8mb4_bin` |         |                      |

```sql
ALTER TABLE `canvas_pixels` CHANGE `x` `x` INT(2) NOT NULL, CHANGE `y` `y` INT(2) NOT NULL, CHANGE `user_id` `user_id` INT(3) NOT NULL, CHANGE `color` `color` VARCHAR(7) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_520_ci NOT NULL;
ALTER TABLE `canvas_pixels` DROP PRIMARY KEY, ADD PRIMARY KEY(`x`, `y`);
ALTER TABLE `canvas_pixels` ADD  FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE RESTRICT ON UPDATE RESTRICT;
```


## `reports`
| Name          | Type   | Collation | Default | Key properties       |
|---------------|--------|-----------|---------|----------------------|
| `id`          | `int`  |           |         | PK, AI               |
| `userId`      | `int`  |           |         | REFERENCES(users.id) |
| `noteId`      | `int`  |           |         | REFERENCES(notes.id) |
| `title`       | `str`  |           |         |                      |
| `description` | `str`  |           |         |                      |
| `time`        | `date` |           |         |                      |

## `threads`
| Name          | Type                                      | Collation | Default | Key properties       |
|---------------|-------------------------------------------|-----------|---------|----------------------|
| `id`          | `int`                                     |           |         | PK, AI               |
| `noteId`      | `int`                                     |           |         | REFERENCES(notes.id) |
| `title`       | `str`                                     |           |         |                      |
| `description` | `enum('CollaborationRequest', 'Comment')` |           |         |                      |

## `messages`
| Name         | Type   | Collation | Default | Key properties         |
|--------------|--------|-----------|---------|------------------------|
| `id`         | `int`  |           |         | PK, AI                 |
| `threadId`   | `int`  |           |         | REFERENCES(threads.id) |
| `senderId`   | `int`  |           |         | REFERENCES(users.id)   |
| `receiverId` | `int`  |           |         | REFERENCES(users.id)   |
| `message`    | `str`  |           |         |                        |
| `read`       | `bool` |           | 0       |                        |
| `date`       | `date` |           |         |                        |