Turbohub is a managed version of the Turbo registry. You can find it here [https://turbohub.dev](https://turbohub.dev?ref=github.com).

# Authentication

You can authenticate with Turbohub in a similar way to docker hub, but you need to manually enter in the url:

```shell
sudo docker login turbohub.dev -u <USERNAME> -p <PASSWORD>
```

To get a username and password you need to make an account at [https://turbohub.dev](https://turbohub.dev?ref=github.com).

# Pushing

To push an image to Turbo Hub, you need to make sure it's properly tagged:

```shell
sudo docker tag <YOUR IMAGE> turbohub.dev/<USERNAME/<YOUR IMAGE>
sudo docker push turbohub.dev/<USERNAME/<YOUR IMAGE>
```