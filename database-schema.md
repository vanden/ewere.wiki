
# Main Tables

## users

|columns name | data type | details|
|:-----------|------------:|:------------:|
id | integer | not null, primary key
name|	string|	not null
username|	string|	not null, indexed, unique
email|	string|	not null (probably not indexed)
password-digest|	string|	not null
session_token|	string|	not null, unique, indexed
created_at|	datetime|	not null
updated_at|	datetime|	not null

## project

|columns name | data type | details|
|:-----------|------------:|:------------:|
id|	integer|	not null, primary key
name|	string|	not null
description|	text|	
team_id|	integer|	not null
created_at|	datetime|	not null
updated_at|	datetime|	not null

## Task
|columns name | data type | details|
|:-----------|------------:|:------------:|
id|	integer|	not null, primary key
title|	text|	not null	
author_id|	integer|	not null
project_id|	integer|
created_at|	datetime|	not null
updated_at|	datetime|	not null


## Team
|columns name | data type | details|
|:-----------|------------:|:------------:|
id|	integer|	not null, primary key
title|	text|	not null	
created_at|	datetime|	not null
updated_at|	datetime|	not null


# Join Tables

## user_projects
|columns name | data type | details|
|:-----------|------------:|:------------:|
id|	integer|	not null, primary key
user_id|	integer|	not null
project_id|	integer|	not null

## user_tasks
|columns name | data type | details|
|:-----------|------------:|:------------:|
id|	integer|	not null, primary key
user_id|	integer|	not null
task_id|	integer|	not null

## project_task
|columns name | data type | details|
|:-----------|------------:|:------------:|
id|	integer|	not null, primary key
project_id|	integer|	not null
task_id	integer|	not null

