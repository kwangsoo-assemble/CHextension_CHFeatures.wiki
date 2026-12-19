# Structure

- `src/main/java/kr/asmbl/chfeatures/Extension.java`: the `@MSExtension` lifecycle class.
- `src/main/java/kr/asmbl/chfeatures/Functions.java`: the `@api` functions (sample: `chf_version()`).

At build time two plugins run.

- `maven-processor-plugin` validates the extension annotations at compile time.
- `exec-maven-plugin` (CacheAnnotations) bundles the annotation cache used at runtime into the jar.

Both plugins are required.
Without them the extension does not load, or loads very slowly.

## References

- Official docs: https://methodscript.com/docs/3.3.5/Extension_Development.html
- Reference extensions: [CHPaper](https://github.com/PseudoKnight/CHPaper), [CHNaughty](https://github.com/PseudoKnight/CHNaughty)
- Build server: https://letsbuild.net/jenkins/
