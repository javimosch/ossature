# ossature

Auto-rigging for humanoid characters in glTF, GLB and VRM, from the command line and built for coding
agents: inspect a rig, map its bones to Godot's humanoid names, rig an unrigged mesh, and stress-test
the skin weights in a rendered sheet.

**Free for noncommercial use. Commercial use needs a licence: javi@intrane.fr** ([intrane.fr](https://intrane.fr))

More on [Machin Technologies](https://machin-technologies.intrane.fr).

## Install (Linux x86_64)

    B=https://github.com/javimosch/ossature/releases/latest/download
    curl -fsSLO $B/ossature-linux-x86_64 -O $B/ossature-linux-x86_64.sha256
    sha256sum -c ossature-linux-x86_64.sha256
    install -Dm755 ossature-linux-x86_64 ~/.local/bin/ossature

## Use

    ossature guide                              # everything an agent needs
    ossature inspect hero.glb                   # what is this character, what is wrong with it
    ossature rig hero.glb -o hero.rigged.glb    # upright, facing +Z, arms out
    ossature flex hero.rigged.glb               # stress poses: then look at the sheet

Early version: humanoid bodies only; no fingers, face, skirt or hair bones.

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE): personal, hobby, study and other noncommercial use is free.
This is not open source, and the source is not published.

**Commercial use needs a licence.** That includes using ossature on a commercial project, and rigging
characters for one with it. You may evaluate it commercially for 30 days without one. To buy, pay 99 EUR once for a business of up to 10 people, covering all the Machin Technologies commercial tools: [price and licence terms](https://machin-technologies.intrane.fr/#terms). Larger companies: **javi@intrane.fr**.
