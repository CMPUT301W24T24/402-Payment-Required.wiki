**Table Name**
| Col Name  |
|-----------|
| Data type |
| Example   |

### Users
| *id*   | name      | imageRef      | email              | phone      | homepage      | geo     | admin   |
|--------|-----------|---------------|--------------------|------------|---------------|---------|---------|
| String | String    | String        | String             | String     | String        | Boolean | Boolean |
| 1f1f1  | chihuahua | chihuahua.png | chihuahua@test.com | 8251231234 | chihuahua.com | true    | false   |

### Events
| *id*   | host      | name     | description   | posterRef   | time                    | location                                  | location_geo_lat | location_geo_long | checkin_id  | checkin_qr    | promote_id  | event_qr  | geo     |  limit  | checkin_amt  |
|--------|-----------|----------|---------------|-------------|-------------------------|-------------------------------------------|------------------|-------------------|-------------|---------------|-------------|-----------|---------|---------|---------|
| String | Reference | String   | String        | String      | Date and time           | String                                    | Float            | Float             | String      | String        | String      | String    | Boolean | Integer | Integer |
| tata   | id_aa     | myevent1 | This is event | poster1.png | 2024-01-01 10:23:00 MST | Engineering Teaching and Learning Complex | 53.5271          | -113.5289         | wadw 11     | checkin.png   | 113134      | event.png | true    | -1      | 31 |

### CheckIn
| *id*   | user   | event   | time                    | location_geo_lat | location_geo_long |
|--------|-----------|------------|-------------------------|------------------|-------------------|
| String | Reference    | Reference     | Date and time           | Float            | Float             |
| random | 1123      | 2245       | 2024-01-01 10:23:00 MST | 53.5271          | -113.5289         |

### SignUpTable
| *id*   | user_id   | event_id   |
|--------|-----------|------------|
| String | String    | String     |
| random | 1123      | 2245       |

### Notifications (inside Events collection)
| *id*   | time             | message    |
|--------|------------------|------------|
| String | Date and time    | String     |
| random | 1123             | 2245       |