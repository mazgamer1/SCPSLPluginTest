using System;
using System.Linq;
using JetBrains.Annotations;
using LabApi.Events.Arguments.PlayerEvents;
using LabApi.Features.Wrappers;
using LabApi.Events.Handlers;
using UnityEngine;

namespace CustomAPI
{
    public class StartedHoldingEventArgs
    {
        public Player Player;
        public Item NewItem;
        public Item OldItem;

        public StartedHoldingEventArgs(Player player, Item newItem, Item oldItem)
        {
            this.Player = player;
            this.NewItem = newItem;
            this.OldItem = oldItem;
        }
    }
    public class StoppedHoldingEventArgs
    {
        public Player Player;
        public Item NewItem;
        public Item OldItem;
        
        public StoppedHoldingEventArgs(Player player, Item newItem, Item oldItem)
        {
            this.Player = player;
            this.NewItem = newItem;
            this.OldItem = oldItem;
        }
    }
    public class DroppedItemEventArgs
    {
        public Player Player;
        public Pickup Pickup;
        public bool Threw;

        public DroppedItemEventArgs(Player player, Pickup pickup, bool threw)
        {
            this.Player = player;
            this.Pickup = pickup;
            this.Threw = threw;
        }
    }
    public class ThrewItemEventArgs
    {
        public Player Player;
        public Pickup Pickup;
        public Rigidbody Rigidbody;

        public ThrewItemEventArgs(Player player, Pickup pickup, Rigidbody rigidbody)
        {
            this.Player = player;
            this.Pickup = pickup;
            this.Rigidbody = rigidbody;
        }
    }
    public class PickedUpItemEventArgs
    {
        public Player Player;
        public Item Item;

        public PickedUpItemEventArgs(Player player, Item item)
        {
            this.Player = player;
            this.Item = item;
        }
    }
    
    public abstract class CustomItemBase
    {
        
        /// <summary>
        /// The name of the item. Will be shown using the hint system upon selected
        /// </summary>
        public string Name;
        /// <summary>
        /// The description of the item. Will be shown using the hint system upon selected.
        /// </summary>
        public string Description;
        /// <summary>
        /// The baseItem of the custom item. This is what base game item to use when creating the custom item.
        /// </summary>
        public ItemType BaseItem;
        
        /// <summary>
        /// This method is only used when creating the item.
        ///
        /// This method should be used ONLY for events that are not already covered with the events that come with the class
        /// such as: Consuming, Shooting, or otherwise interacting with the item.
        /// Anything else should be added DIRECTLY to prexisting methods
        /// </summary>
        public abstract void Enable();
        /// <summary>
        /// This method is only used when destroying or normalizing the item.
        ///
        /// Ensure no memory leaks happen, properly delete all extra functions
        /// </summary>
        public abstract void Disable();
        
        /// <summary>
        /// Gets invoked when the player starts holding the item
        /// </summary>
        public event EventHandler<StartedHoldingEventArgs> StartedHolding;
        /// <summary>
        /// Gets invoked when the player stops holding the item. Note: Check to see if this gets properly invoked
        /// if the player throws or drops the item
        /// </summary>
        public event EventHandler<StoppedHoldingEventArgs> StoppedHolding;
        /// <summary>
        /// Gets invoked when the player drops the item. Note: Check to see if this gets properly invoked
        /// if the player dies or throws the item
        /// </summary>
        public event EventHandler<DroppedItemEventArgs> DroppedItem;
        /// <summary>
        /// Gets invoked when the player throws the item.
        /// </summary>
        public event EventHandler<ThrewItemEventArgs> ThrewItem;
        /// <summary>
        /// Gets invoked when the player picks up the item.
        /// </summary>
        public event EventHandler<PickedUpItemEventArgs> PickedUpItem;
        
        /// <summary>
        /// This function executes after the item has been created. Use this to change any base variables of the item (Like maximum ammo, for example)
        /// </summary>
        /// <param name="item">The custom item as a Pickup type</param>
        public abstract void OnCreate(Pickup item);
        
        private readonly ushort _serial;

        private void EnableBaseHandlers()
        {
            PlayerEvents.DroppedItem += OnDroppedItemHandler;
            PlayerEvents.ThrewItem += OnThrewItemHandler;
            PlayerEvents.PickedUpItem += OnPickedUpItemHandler;
            PlayerEvents.ChangedItem += OnChangedItemHandler;

            StartedHolding += DisplayNameHint;
        }
        private void DisableBaseHandlers()
        {
            PlayerEvents.DroppedItem -= OnDroppedItemHandler;
            PlayerEvents.ThrewItem -= OnThrewItemHandler;
            PlayerEvents.PickedUpItem -= OnPickedUpItemHandler;
            PlayerEvents.ChangedItem -= OnChangedItemHandler;
        }

        private void OnDroppedItemHandler(PlayerDroppedItemEventArgs ev)
        {
            if (ev.Pickup.Serial != _serial) return;

            var arguments = new DroppedItemEventArgs(ev.Player, ev.Pickup, ev.Throw);
            
            DroppedItem?.Invoke(this, arguments);
        }
        private void OnThrewItemHandler(PlayerThrewItemEventArgs ev)
        {
            if (ev.Pickup.Serial != _serial) return;
            
            var arguments = new ThrewItemEventArgs(ev.Player, ev.Pickup, ev.Rigidbody);
            
            ThrewItem?.Invoke(this, arguments);
        }
        private void OnPickedUpItemHandler(PlayerPickedUpItemEventArgs ev)
        {
            if (ev.Item.Serial != _serial) return;
            
            var arguments = new PickedUpItemEventArgs(ev.Player, ev.Item);
            PickedUpItem?.Invoke(this, arguments);
        }
        private void OnChangedItemHandler(PlayerChangedItemEventArgs ev)
        {
            if (ev.OldItem?.Serial == _serial)
            {
                var arguments = new StartedHoldingEventArgs(ev.Player, ev.NewItem, ev.OldItem);
                
                StartedHolding?.Invoke(this, arguments);
                
            }
            
            else if (ev.NewItem?.Serial == _serial)
            {
                var arguments = new StoppedHoldingEventArgs(ev.Player, ev.NewItem, ev.OldItem);
                
                StoppedHolding?.Invoke(this, arguments);
            }
        }

        protected CustomItemBase()
        {
            var item = Pickup.Create(BaseItem, new Vector3(0,0,0));

            if (item == null)
            {
                LabApi.Features.Console.Logger.Error("Error in creating item");
                return;
            }
            
            this._serial = item.Serial;
            
            EnableBaseHandlers();
            Enable();
        }
        
        /// <summary>
        /// Attempts to destroy the instance of the custom item. Will NOT leave behind the base game item.
        /// </summary>
        public void DestroyItem()
        {
            var item = GetPickup();
            item.Destroy();
            DisableBaseHandlers();
            Disable();
        }
        
        public Item GetItem()
        {
            var item = Item.Get(_serial);
            return item;
        }
        
        public Pickup GetPickup()
        {
            var pickup = Pickup.Get(_serial);
            return pickup;
        }
        
        /// <summary>
        /// Gets the player who currently has the custom item in their inventory
        /// </summary>
        /// <returns>The player who currently holds the custom item. Returns null if no player currently holds the item</returns>
        [CanBeNull]
        public Player GetPlayerHolder()
        {
            return GetItem().CurrentOwner;
        }

        /// <summary>
        /// Displays the name and description of the item to the player
        /// </summary>
        private void DisplayNameHint(System.Object sender, StartedHoldingEventArgs ev)
        {
            // Note: All the values here are temporary. I made this entire abstract class at work, so i dont have access to the game to ensure the values fit. Sorry lol.
            var player = ev.Player;
            
            var hint = Name;

            var offset = -0.5 * Name.Length + -0.5 * Description.Length;
            
            hint += "<Voffset=-25><pos=" + offset + "><color=Blue>";
            hint += Description;
            hint +=  "</color></pos></Voffset>";
            
            player.SendHint(hint);
        }

        /// <summary>
        /// Gets the serial of the current Item. It is typically better to use GetItem() or GetPickup().
        /// </summary>
        /// <returns>Serial number of the item.</returns>
        public ushort GetSerial()
        {
            return _serial;
        }
    }
