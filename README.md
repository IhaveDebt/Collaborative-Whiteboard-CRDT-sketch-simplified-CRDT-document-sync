/**
 * Collaborative Whiteboard (CRDT) demo (crdt_whiteboard.ts)
 *
 * Implements a very small CRDT for drawing strokes as append-only ops.
 * Demonstrates merging ops from multiple peers deterministically.
 *
 * Usage: ts-node src/crdt_whiteboard.ts
 */
type Stroke = { id: string; from: [number,number]; to: [number,number]; color?: string; ts: number };
type Op = { stroke: Stroke; actor: string };

function mergeOps(a: Op[], b: Op[]): Op[] {
  const map = new Map<string, Op>();
  for (const op of [...a, ...b]) {
    map.set(op.stroke.id, op);
  }
  // deterministic order by timestamp then actor
  return Array.from(map.values()).sort((x,y) => x.stroke.ts - y.stroke.ts || x.actor.localeCompare(y.actor));
}

// Demo
(function demo(){
  const peerA: Op[] = [
    { actor: 'A', stroke: { id: 's1', from:[0,0], to:[10,10], color:'red', ts: 1000 } }
  ];
  const peerB: Op[] = [
    { actor: 'B', stroke: { id: 's2', from:[5,5], to:[15,15], color:'blue', ts: 1001 } }
  ];
  const merged = mergeOps(peerA, peerB);
  console.log('Merged ops:', merged);
})();
