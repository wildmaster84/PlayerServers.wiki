
****[## « Back to PlayerServers Wiki]('https://www.spigotmc.org/wiki/playerservers/?noRedirect=1')**
~~ ## -----------[S]-----------[S]-----------[S]----------~~[/S][/S][/S]
## 
  # **PlayerServers API Usage and Info »**

**[API JavaDocs]('http://cakemine.net/javadocs/PlayerServersAPI/')**

## **Getting Started »**

1. [**Install**]('https://maven.apache.org/guides/mini/guide-3rd-party-jars-local.html') PlayerServers in your local maven repo.
1. Add it to your **pom.xml**:
~~~
    <dependency>
        <groupId>net.cakemine</groupId>
        <artifactId>PlayerServers</artifactId>
        <version>1.9.1-SNAPSHOT</version>
    </dependency>
~~~

1. **Get an instance** of the API.
~~~
PlayerServersApi psApi = PlayerServers.getApi();
~~~



## Example API method »

Get an integer for the current server port of a ProxiedPlayer's server.

~~~
int getPlayerServerPort(ProxiedPlayer player) {
        return PlayerServers.getApi().getPlayerServerPort(player.getUniqueId());
}
~~~


OR (if you've gotten the instance already and set it to a variable like the example above)

~~~
int getPlayerServerPort(ProxiedPlayer player) {
        return psApi.getPlayerServerPort(player.getUniqueId());
}
~~~




## **Example Event »**
~~~
import net.cakemine.playerservers.bungee.events.ServerStartEvent;

public class Listeners implements Listener {

        @EventHandler
        public void onServerStart(ServerStartEvent event) {
                if (true) { //always true
                        event.setCancelled(true);  //cancels the server starting event
                }
        }
}
~~~
