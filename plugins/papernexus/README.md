# Paper Nexus

Find related scientific papers through their citation network.

Paper Nexus maps the scientific literature by its citations, using the
scholarly works in OpenAlex and Semantic Scholar. This plugin connects Claude
to the hosted Paper Nexus server and adds four skills that teach Claude how
to work with its tools.

You sign in with a Paper Nexus account the first time Claude uses the server;
a free account works. Sign-in uses OAuth: Claude opens a Paper Nexus page
where you sign in and allow access.

## Skills

| Skill | Use it to |
|---|---|
| find-related-papers | Find the papers related to ones you name: literature reviews, what to read next, work that builds on a paper |
| check-references | Check a reference list or BibTeX file: is each reference a real paper, and are its title, year, first author and DOI right? |
| build-bibliography | Get BibTeX, RIS or CSL-JSON for papers, from Paper Nexus's records rather than Claude's memory |
| find-missing-papers | Find what a draft's references, a reading list or a library collection is missing |

## What Claude can do with it

- Find a paper by its title, DOI or arXiv id.
- Get papers related to one or more papers through their citation network,
  or to a library collection, ordered by how closely they are related, how
  central they are, reviews first or most recent first, leaving out papers
  you already have.
- Read a paper's details, subject, keywords, summary, references and the
  papers citing it.
- Check a reference list for made-up or garbled references.
- Export citations as BibTeX, RIS or CSL-JSON.
- Browse your Paper Nexus library, save papers to it, and move or remove
  papers and collections, each only with the permission you grant when you
  connect.

Each recommendation says which of your papers it is linked to and how, so
Claude can tell you why a paper is there. Every paper comes with a link to
its page on Paper Nexus, and each set of recommendations with a link that
opens the whole citation graph.

## Allowance

A free account gets 10 recommendation or citing-paper requests a week and
100 lookups a day. Premium gets 200 requests and 5,000 lookups a day. Claude
can ask the server how many are left.

## Privacy

Paper Nexus never sees your conversation, only the tool calls Claude makes.
Library access is asked for separately when you connect, and only the
permission to move and remove papers can take anything out of your library.
You can see and revoke connected apps from your Paper Nexus account page.

## Data

Results are built from OpenAlex, released under CC0 1.0, and the Semantic
Scholar Academic Graph, made available under the ODC Attribution License.
If you publish work that uses it, please cite Kinney et al., The Semantic
Scholar Open Data Platform (2023).

## Support

Open an issue on the plugin's repository, or email the Paper Nexus team from
the contact details on the Paper Nexus site.
