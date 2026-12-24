# thoughtbot prayers

thoughtbot style and collaboration guides packaged as pray fragments and skills.

Unofficial GitHub fork of [thoughtbot/guides](https://github.com/thoughtbot/guides), converted into [pray](https://github.com/kiskolabs/pray) packages. This repository is not affiliated with or endorsed by the upstream authors.

Upstream text is CC BY 3.0. Attribute thoughtbot, inc. when redistributing. Packaging files are MIT.

Standing rules render into `AGENTS.md`. Situational procedures render as skills under `.agents/skills/`.

## Install pray

```sh
cargo install pray-cli --locked
```

Use pray 1.33.0 or newer.

## Use from a git source

```prayfile
prayfile "1"

source "thoughtbot", git: "https://github.com/Prayfile/thoughtbot-prayers.git", distribution: "prayers"

compose "AGENTS.md" do
  pray ".agents/project.md"
  pray "thoughtbot/getting-started", "~> 0.1", export: "guidance"
  pray "thoughtbot/overview", "~> 0.1", export: "guidance"
  pray "thoughtbot/principles", "~> 0.1", export: "guidance"
end

tree ".agents/skills" do
  pray "thoughtbot/accessibility", "~> 0.1", export: "skill"
  pray "thoughtbot/android", "~> 0.1", export: "skill"
  pray "thoughtbot/bash", "~> 0.1", export: "skill"
  pray "thoughtbot/code-review", "~> 0.1", export: "skill"
  pray "thoughtbot/css", "~> 0.1", export: "skill"
  pray "thoughtbot/data", "~> 0.1", export: "skill"
  pray "thoughtbot/email", "~> 0.1", export: "skill"
  pray "thoughtbot/erb", "~> 0.1", export: "skill"
  pray "thoughtbot/general", "~> 0.1", export: "skill"
  pray "thoughtbot/git", "~> 0.1", export: "skill"
  pray "thoughtbot/graphql", "~> 0.1", export: "skill"
  pray "thoughtbot/html", "~> 0.1", export: "skill"
  pray "thoughtbot/ios", "~> 0.1", export: "skill"
  pray "thoughtbot/javascript-typescript", "~> 0.1", export: "skill"
  pray "thoughtbot/object-oriented-design", "~> 0.1", export: "skill"
  pray "thoughtbot/open-source", "~> 0.1", export: "skill"
  pray "thoughtbot/postgres", "~> 0.1", export: "skill"
  pray "thoughtbot/principles", "~> 0.1", export: "skill"
  pray "thoughtbot/product-review", "~> 0.1", export: "skill"
  pray "thoughtbot/production", "~> 0.1", export: "skill"
  pray "thoughtbot/python", "~> 0.1", export: "skill"
  pray "thoughtbot/rails", "~> 0.1", export: "skill"
  pray "thoughtbot/react", "~> 0.1", export: "skill"
  pray "thoughtbot/react-native", "~> 0.1", export: "skill"
  pray "thoughtbot/relational-databases", "~> 0.1", export: "skill"
  pray "thoughtbot/ruby", "~> 0.1", export: "skill"
  pray "thoughtbot/sass", "~> 0.1", export: "skill"
  pray "thoughtbot/security", "~> 0.1", export: "skill"
  pray "thoughtbot/shell", "~> 0.1", export: "skill"
  pray "thoughtbot/software-processes", "~> 0.1", export: "skill"
  pray "thoughtbot/swift", "~> 0.1", export: "skill"
  pray "thoughtbot/tech-stack", "~> 0.1", export: "skill"
  pray "thoughtbot/testing-jest", "~> 0.1", export: "skill"
  pray "thoughtbot/testing-rspec", "~> 0.1", export: "skill"
  pray "thoughtbot/web", "~> 0.1", export: "skill"
  pray "thoughtbot/web-performance", "~> 0.1", export: "skill"
end
```

## Use from a path checkout

```prayfile
prayfile "1"

source "thoughtbot", path: "../thoughtbot-prayers/prayers"

compose "AGENTS.md" do
  pray ".agents/project.md"
  pray "thoughtbot/getting-started", "~> 0.1", export: "guidance"
  pray "thoughtbot/overview", "~> 0.1", export: "guidance"
  pray "thoughtbot/principles", "~> 0.1", export: "guidance"
end

tree ".agents/skills" do
  pray "thoughtbot/accessibility", "~> 0.1", export: "skill"
  pray "thoughtbot/android", "~> 0.1", export: "skill"
  pray "thoughtbot/bash", "~> 0.1", export: "skill"
  pray "thoughtbot/code-review", "~> 0.1", export: "skill"
  pray "thoughtbot/css", "~> 0.1", export: "skill"
  pray "thoughtbot/data", "~> 0.1", export: "skill"
  pray "thoughtbot/email", "~> 0.1", export: "skill"
  pray "thoughtbot/erb", "~> 0.1", export: "skill"
  pray "thoughtbot/general", "~> 0.1", export: "skill"
  pray "thoughtbot/git", "~> 0.1", export: "skill"
  pray "thoughtbot/graphql", "~> 0.1", export: "skill"
  pray "thoughtbot/html", "~> 0.1", export: "skill"
  pray "thoughtbot/ios", "~> 0.1", export: "skill"
  pray "thoughtbot/javascript-typescript", "~> 0.1", export: "skill"
  pray "thoughtbot/object-oriented-design", "~> 0.1", export: "skill"
  pray "thoughtbot/open-source", "~> 0.1", export: "skill"
  pray "thoughtbot/postgres", "~> 0.1", export: "skill"
  pray "thoughtbot/principles", "~> 0.1", export: "skill"
  pray "thoughtbot/product-review", "~> 0.1", export: "skill"
  pray "thoughtbot/production", "~> 0.1", export: "skill"
  pray "thoughtbot/python", "~> 0.1", export: "skill"
  pray "thoughtbot/rails", "~> 0.1", export: "skill"
  pray "thoughtbot/react", "~> 0.1", export: "skill"
  pray "thoughtbot/react-native", "~> 0.1", export: "skill"
  pray "thoughtbot/relational-databases", "~> 0.1", export: "skill"
  pray "thoughtbot/ruby", "~> 0.1", export: "skill"
  pray "thoughtbot/sass", "~> 0.1", export: "skill"
  pray "thoughtbot/security", "~> 0.1", export: "skill"
  pray "thoughtbot/shell", "~> 0.1", export: "skill"
  pray "thoughtbot/software-processes", "~> 0.1", export: "skill"
  pray "thoughtbot/swift", "~> 0.1", export: "skill"
  pray "thoughtbot/tech-stack", "~> 0.1", export: "skill"
  pray "thoughtbot/testing-jest", "~> 0.1", export: "skill"
  pray "thoughtbot/testing-rspec", "~> 0.1", export: "skill"
  pray "thoughtbot/web", "~> 0.1", export: "skill"
  pray "thoughtbot/web-performance", "~> 0.1", export: "skill"
end
```

Then:

```sh
pray install
pray verify
```

## Package catalog

- `thoughtbot/accessibility` - thoughtbot accessibility guide as pray fragment and skill
- `thoughtbot/android` - thoughtbot android guide as pray fragment and skill
- `thoughtbot/bash` - thoughtbot bash guide as pray fragment and skill
- `thoughtbot/code-review` - thoughtbot code-review guide as pray fragment and skill
- `thoughtbot/css` - thoughtbot css guide as pray fragment and skill
- `thoughtbot/data` - thoughtbot data guide as pray fragment and skill
- `thoughtbot/email` - thoughtbot email guide as pray fragment and skill
- `thoughtbot/erb` - thoughtbot erb guide as pray fragment and skill
- `thoughtbot/general` - thoughtbot general guide as pray fragment and skill
- `thoughtbot/git` - thoughtbot git guide as pray fragment and skill
- `thoughtbot/graphql` - thoughtbot graphql guide as pray fragment and skill
- `thoughtbot/html` - thoughtbot html guide as pray fragment and skill
- `thoughtbot/ios` - thoughtbot ios guide as pray fragment and skill
- `thoughtbot/javascript-typescript` - thoughtbot javascript-typescript guide as pray fragment and skill
- `thoughtbot/object-oriented-design` - thoughtbot object-oriented-design guide as pray fragment and skill
- `thoughtbot/open-source` - thoughtbot open-source guide as pray fragment and skill
- `thoughtbot/postgres` - thoughtbot postgres guide as pray fragment and skill
- `thoughtbot/principles` - High-level thoughtbot guide principles
- `thoughtbot/product-review` - thoughtbot product-review guide as pray fragment and skill
- `thoughtbot/production` - thoughtbot production guide as pray fragment and skill
- `thoughtbot/python` - thoughtbot python guide as pray fragment and skill
- `thoughtbot/rails` - thoughtbot rails guide as pray fragment and skill
- `thoughtbot/react` - thoughtbot react guide as pray fragment and skill
- `thoughtbot/react-native` - thoughtbot react-native guide as pray fragment and skill
- `thoughtbot/relational-databases` - thoughtbot relational-databases guide as pray fragment and skill
- `thoughtbot/ruby` - thoughtbot ruby guide as pray fragment and skill
- `thoughtbot/sass` - thoughtbot sass guide as pray fragment and skill
- `thoughtbot/security` - thoughtbot security guide as pray fragment and skill
- `thoughtbot/shell` - thoughtbot shell guide as pray fragment and skill
- `thoughtbot/software-processes` - thoughtbot software processes guide as pray fragment and skill
- `thoughtbot/swift` - thoughtbot swift guide as pray fragment and skill
- `thoughtbot/tech-stack` - thoughtbot tech-stack guide as pray fragment and skill
- `thoughtbot/testing-jest` - thoughtbot testing-jest guide as pray fragment and skill
- `thoughtbot/testing-rspec` - thoughtbot testing-rspec guide as pray fragment and skill
- `thoughtbot/web` - thoughtbot web guide as pray fragment and skill
- `thoughtbot/web-performance` - thoughtbot web-performance guide as pray fragment and skill

## Develop this repository

```sh
pray install
pray verify
pray package
```

Source prayers live under `prayers/<name>/`. Git install reads the published `prayers/v1/` catalog.
