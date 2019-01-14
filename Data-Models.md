Here's how our data is modeled!

## User
- Enum user_type - [Delegate, EB, Admin]
- String username
- String password
- String profile_picture_path

## Council
- String council_name
- String council_banner_path

## Event
- String event_name
- String event_logo_path

## Message
- User sender
- User receiver
- TimeStamp timestamp
- Bool ViaEB?
- String content
