```
import org.springframework.boot.SpringApplication;
import org.springframework.boot.env.EnvironmentPostProcessor;
import org.springframework.core.env.ConfigurableEnvironment;
import org.springframework.core.io.ClassPathResource;
import org.springframework.boot.env.PropertiesPropertySourceLoader;

import java.io.IOException;

public class GitEnvironmentPostProcessor implements EnvironmentPostProcessor {
    @Override
    public void postProcessEnvironment(ConfigurableEnvironment environment, SpringApplication application) {
        var resource = new ClassPathResource("git.properties");
        if (resource.exists()) {
            try {
                var loader = new PropertiesPropertySourceLoader();
                var sources = loader.load("git", resource);
                environment.getPropertySources().addLast(sources.get(0));
            } catch (IOException ignored) {
                // ignore
            }
        }
    }
}
```

Puis créer  
```
src/main/resources/META-INF/spring/org.springframework.boot.env.EnvironmentPostProcessor

```
avec
```
com.example.GitEnvironmentPostProcessor
``` 

``` 
██████╗  █████╗ ████████╗ █████╗      ██████╗ ██████╗ ██╗     ██╗     ███████╗ ██████╗████████╗ ██████╗ ██████╗ 
██╔══██╗██╔══██╗╚══██╔══╝██╔══██╗    ██╔════╝██╔═══██╗██║     ██║     ██╔════╝██╔════╝╚══██╔══╝██╔═══██╗██╔══██╗
██║  ██║███████║   ██║   ███████║    ██║     ██║   ██║██║     ██║     █████╗  ██║        ██║   ██║   ██║██████╔╝
██║  ██║██╔══██║   ██║   ██╔══██║    ██║     ██║   ██║██║     ██║     ██╔══╝  ██║        ██║   ██║   ██║██╔══██╗
██████╔╝██║  ██║   ██║   ██║  ██║    ╚██████╗╚██████╔╝███████╗███████╗███████╗╚██████╗   ██║   ╚██████╔╝██║  ██║
╚═════╝ ╚═╝  ╚═╝   ╚═╝   ╚═╝  ╚═╝     ╚═════╝ ╚═════╝ ╚══════╝╚══════╝╚══════╝ ╚═════╝   ╚═╝    ╚═════╝ ╚═╝  ╚═╝
                                                                                                                
██████╗  █████╗ ████████╗ ██████╗██╗  ██╗                                                                       
██╔══██╗██╔══██╗╚══██╔══╝██╔════╝██║  ██║                                                                       
██████╔╝███████║   ██║   ██║     ███████║                                                                       
██╔══██╗██╔══██║   ██║   ██║     ██╔══██║                                                                       
██████╔╝██║  ██║   ██║   ╚██████╗██║  ██║                                                                       
╚═════╝ ╚═╝  ╚═╝   ╚═╝    ╚═════╝╚═╝  ╚═╝
``` 