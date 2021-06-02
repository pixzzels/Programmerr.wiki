# Database Schema

![database schema](https://i.ibb.co/3BwVdkw/Screen-Shot-2021-06-02-at-2-29-00-PM.png)

## `User`
| column name     | data type | details                 |
|-----------------|-----------|-------------------------|
| id              | integer   | not null, primary key   |
| seller          | boolean   | not null, default=false |
| email           | string    | not null                |
| username        | string    | not null                |
| hashed_password | string    | not null                |
| profile_img     | string    | not null                |
| description     | string    | not null                |
| created_at      | datetime  | not null                |
| updated_at      | datetime  | not null                |

## `Language`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| level       | string    | not null              |

## `UserLanguage`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| language_id | integer   | not null              |

## `Skill`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| level       | string    | not null              |

## `UserSkill`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| skill_id    | integer   | not null              |

## `Occupation`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| start_year  | integer   | not null              |
| end_year    | integer   | not null              |

## `UserOccupation`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null              |
| occupation_id | integer   | not null              |

## `Category`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |

## `ServiceType`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| category_id | integer   | not null              |

## `ProgrammingLanguage`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |

## `WebMegadata`
| column name             | data type | details               |
|-------------------------|-----------|-----------------------|
| id                      | integer   | not null, primary key |
| name                    | string    | not null              |
| programming_language_id | integer   | not null              |

## `WebBasic`
| column name    | data type | details                 |
|----------------|-----------|-------------------------|
| id             | integer   | not null, primary key   |
| title          | string    | not null                |
| description    | string    | not null                |
| delivery_time  | integer   | not null                |
| pages          | integer   | not null                |
| design         | boolean   | not null, default=false |
| content_upload | boolean   | not null, default=false |
| source_code    | boolean   | not null, default=false |
| revisions      | integer   | not null                |
| price          | float     | not null                |

## `WebStandard`
| column name    | data type | details                 |
|----------------|-----------|-------------------------|
| id             | integer   | not null, primary key   |
| title          | string    | not null                |
| description    | string    | not null                |
| delivery_time  | integer   | not null                |
| pages          | integer   | not null                |
| design         | boolean   | not null, default=false |
| content_upload | boolean   | not null, default=false |
| source_code    | boolean   | not null, default=false |
| revisions      | integer   | not null                |
| price          | float     | not null                |

## `WebPremium`
| column name    | data type | details                 |
|----------------|-----------|-------------------------|
| id             | integer   | not null, primary key   |
| title          | string    | not null                |
| description    | string    | not null                |
| delivery_time  | integer   | not null                |
| pages          | integer   | not null                |
| design         | boolean   | not null, default=false |
| content_upload | boolean   | not null, default=false |
| source_code    | boolean   | not null, default=false |
| revisions      | integer   | not null                |
| price          | float     | not null                |

## `WebPackage`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| web_basic_id    | integer   | not null              |
| web_standard_id | integer   |                       |
| web_premium_id  | integer   |                       |

## `Service`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| title           | string    | not null              |
| description     | string    | not null              |
| listing_img     | string    | not null              |
| price           | float     | not null              |
| user_id         | integer   | not null              |
| category_id     | integer   | not null              |
| service_type_id | integer   | not null              |
| web_metadata_id | integer   | not null              |
| web_package_id  | integer   | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## `Requirements`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| question    | string    | not null              |

## `ServiceRequirements`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| requirement_id | integer   | not null              |
| question_id    | integer   | not null              |

## `ReqAnswer`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| answer      | string    | not null              |
| question_id | integer   | not null              |
| user_id     | integer   | not null              |

## `UserBuy`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| user_sold_id | integer   | not null              |
| service_id   | integer   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

## `UserSell`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_bought_id | integer   | not null              |
| service_id     | integer   | not null              |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |

## `Review`
| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | integer   | not null, primary key   |
| title       | string    | not null                |
| description | string    | not null                |
| score       | integer   | not null                |
| user_id     | integer   | not null                |
| service_id  | boolean   | not null, default=false |
| created_at  | boolean   | not null, default=false |




