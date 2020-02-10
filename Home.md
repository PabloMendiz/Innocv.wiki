This excersice belongs to https://github.com/daniel-rivero

### Android Exercise

You have a develop the Android app for an IUD (AKA CRUD) example application. We provide the HTTP REST endpoints and you have to build everything from there.

The only mandatory requirement is to use Android as framework and make it look awesome.

Other optional and desirable features:
(Choose those which you feel comfortable with)

- **Functional**
  - (Client side) List filtering
  - Adaptive Layout
  - Undo feature in edition
  - Server error handling
  - Unit and UI testing
  - Multi-language support

- **Design**
  - Use the material theme

#### Suggestions

Feel free to use any third library you like.

Small files and semantic folder structure will be appreciated.

We like fragments, they help to keep the files small. Not mandatory.

Our applications are built in Kotlin, it would a bonus if you make the exercise with this also.

We know is a very ~~stupid~~ simple app (it's an exercise), but work thinking it's the beginning of a larger project. Some elements have no sense for the IUD requirement but it would be great if anyone want to add the IUD for another entity.

We are very (VERY) strict with naming and conventions ([the "other" hard problem](https://martinfowler.com/bliki/TwoHardThings.html)). There is no Good Convention, just choose one and keep it coherent.

Publishing the work on GitHub will be a plus.

#### API
- Data format: **JSON**

#### User Model

``` kotlin
class User {
  val id: Int // database entity
  val name: String
  val birthdate: DateTime
}
```

#### Endpoints

- You can find the API documentation [here](https://hello-world.innocv.com/SWAGGER/).