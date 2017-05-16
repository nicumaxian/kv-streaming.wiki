# Creation
In order to send an POJO you have to :
1. Create POJO which:
    1. implements **com.koniosoftworks.kvstreaming.domain.dto.NetworkSerializable**
    2. define an empty constructor
2. Create PacketType with Model = POCO from **1**

# Serializer/Deserializer
**com.koniosoftworks.kvstreaming.domain.io.Deserializer** - Used for retrieving data from Socket Input Stream. (receive POJO values through it)
**com.koniosoftworks.kvstreaming.domain.io.Serializer** - Used for sending data to Socket Output Stream. (send POJO values through it)