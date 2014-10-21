Use the event / louse signalling system by jquery (can optimize to another one later):

every user action signals (trigger in jquery), i.e. $.trigger
signal name: 'user-action'
contents object:
 who: <user-or-undefined>
 when: time since epoch (1970 1st of January 00:00) (must be consistently increasing, i.e. provides ordering)
 what: key in a list (provided in history module)
 additional keys determined by what
 mouse: x, y, action in ['up', 'down', 'move']
 (can reuse jquery event? probably a good idea)
 keyboard: key code (again reuse jquery event - assuming it is light weight enough / not a problem to carry a reference to)

every graph change signals
signal name: 'graph-change'
this is used both for history and for undo (both listen, i.e. use $.on)
contents: reuse existing stuff. Every change should allow multiple changes, so atomic changes can be committed. Every change must be reversible, except when it isn't - a load can initially be non reversible (it probably should be reversible though).