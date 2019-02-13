```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.context.properties.bind.BindResult;
import org.springframework.boot.context.properties.bind.Binder;
import org.springframework.boot.context.properties.bind.PropertySourcesPlaceholdersResolver;
import org.springframework.boot.context.properties.source.ConfigurationPropertySources;
import org.springframework.core.env.ConfigurableEnvironment;
import org.springframework.core.env.Environment;
import org.springframework.core.env.PropertySources;
import org.springframework.util.Assert;
import org.springframework.util.PropertyPlaceholderHelper;
import org.springframework.util.SystemPropertyUtils;

import java.util.NoSuchElementException;

public class ConfigUtil {

    private static final Logger log = LoggerFactory.getLogger(ConfigUtil.class);

    private static PropertySources getSources(Environment environment) {
        Assert.notNull(environment, "Environment must not be null");
        Assert.isInstanceOf(ConfigurableEnvironment.class, environment,
                "Environment must be a ConfigurableEnvironment");
        return ((ConfigurableEnvironment) environment).getPropertySources();
    }

    @SuppressWarnings("unchecked")
    public static <T> T getConfig(Environment environment, String prefix, Class<T> claz) {
        try {
            PropertyPlaceholderHelper helper = new PropertyPlaceholderHelper(SystemPropertyUtils.PLACEHOLDER_PREFIX,
                    SystemPropertyUtils.PLACEHOLDER_SUFFIX,
                    SystemPropertyUtils.VALUE_SEPARATOR, true);
            PropertySources sources = getSources(environment);

            PropertySourcesPlaceholdersResolver placeholdersResolver = new PropertySourcesPlaceholdersResolver(sources, helper);
            Binder binder = new Binder(ConfigurationPropertySources.get(environment), placeholdersResolver);
            BindResult<T> binderResult = binder.bind(prefix, claz);
            return binderResult.get();
        } catch (NoSuchElementException e) {
            log.info("没有发现配置，prefix={}", prefix);
            return null;
        } catch (Exception e) {
            log.error("解析配置参数失败, prefix={}", prefix, e);
            throw new RuntimeException(e);
        }
    }
}
```