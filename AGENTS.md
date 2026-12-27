# AGENTS.md for plexus-pom

Follow the [Plexus guide](https://github.com/codehaus-plexus/.github/blob/master/CONTRIBUTING.md). Changes to this parent affect all inheriting projects.

- A green build here proves little, because the repository has no code. Install the changed POM locally, set it as the parent of a project that uses the changed part, and run that project's `mvn verify`. Name the projects you built in the pull request.
- Ask on the issue before you raise the Java or Maven baseline or add a plugin, profile or enforcer rule.
- Projects override single plugin versions through the `version.<artifactId>` properties, so do not rename or remove one.
- Move `version.open-java-format` and `version.open-java-format-17` together, or the build formats differently on JDK 17 and JDK 21.
- `README.md` and `src/site/markdown/index.md` both describe the baselines, formatting and release setup; keep them in step.

