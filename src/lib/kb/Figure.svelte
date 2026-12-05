<script lang="ts">
  import reports from '#lib/data/reports-4471.json';
  import notes from '#lib/data/desk-notes.json';
  import { causeOf, groupByCause, readAs, ticketCause, uniqueById, type Cause, type Report } from '#lib/kb/causes';
  import { tenantOf } from '#lib/kb/locales';

  // One figure from the desk's logic, for a paragraph that needs it: the words stay in the page
  // and the number is computed here. Prints the digits alone.
  // In a page, never open a line with it: mdsvex treats a component that starts a line as a block,
  // and the markdown of the rest of that paragraph is then printed as literal text.
  type What = 'causes' | 'uncovered' | 'reports' | 'tenants' | 'misTagged' | 'taggedAs' | 'readAs';

  let {
    ticket,
    what,
    cause,
    tag,
    note = 'oneDayMove',
  }: { ticket: number; what: What; cause?: Cause; tag?: string; note?: keyof typeof notes } = $props();

  const merged = $derived(uniqueById(reports as Report[]).filter((r) => r.mergedInto === ticket));
  const groups = $derived(groupByCause(merged, tenantOf));
  const owner = $derived(ticketCause(groups, ticket));
  const group = (name?: Cause) => groups.find((g) => g.cause === name);

  const figures: Record<What, () => number> = {
    causes: () => groups.length,
    // Causes the ticket is not filed under.
    uncovered: () => groups.filter((g) => g.cause !== owner).length,
    reports: () => (cause ? group(cause)?.reports : merged)?.length ?? 0,
    tenants: () => group(cause)?.tenants ?? 0,
    misTagged: () => merged.filter((r) => (causeOf(r, tenantOf(r)) ?? 'unplaced') !== r.meta.intakeTag).length,
    taggedAs: () => group(cause)?.taggedAs[tag ?? ''] ?? 0,
    readAs: () => groups.filter((g) => g.cause === cause).reduce((n, g) => n + readAs(g, notes[note]), 0),
  };

  const value = $derived(figures[what]());
</script>

{value}
