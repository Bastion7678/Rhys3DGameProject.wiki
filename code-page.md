this is the page where i will keep all the code i used for my game:

```cs
public class BowVersion1 : MonoBehaviour
{

    public UnityEvent OnGunShoot;
    public float FireCooldown;
    private float CurrentCooldown;

    [SerializeField]
    RangedDamage RangedDamageScript;
    void Start()
    {
        CurrentCooldown = FireCooldown;
    }

    void Update()
    {
        if (Input.GetMouseButtonDown(0))
        {
            if (CurrentCooldown >= FireCooldown)
            {
                OnGunShoot.Invoke();
                RangedDamageScript = GetComponent<RangedDamage>();
                RangedDamageScript.Shoot();
                CurrentCooldown = 0;
            }
        }
        else
        {
            if (CurrentCooldown < FireCooldown)
            {
                CurrentCooldown += Time.deltaTime;
            }

        }
    }
}
```
this was my code for the bow i created which is what gave me a fire cooldown and damage and range changer.

```cs
using NUnit.Framework;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;


public class RangedDamage : MonoBehaviour
{
    public float Damage;
    public float BulletRange;
    private Transform PlayerCamera;

    private void Start()
    {
        PlayerCamera = Camera.main.transform;
    }

    public void Shoot()
    {

        Debug.Log("shot");
        Ray gunRay = new Ray(PlayerCamera.position, PlayerCamera.forward);
        if (Physics.Raycast(gunRay, out RaycastHit hitInfo, BulletRange))
        {
            Debug.Log("hit");
            if (hitInfo.collider.gameObject.TryGetComponent(out Targets enemy))
            {
                enemy.Health -= Damage;
                Debug.Log("Hits");
            }
            

            
        }
    }
```

```cs
using UnityEngine;

public class Targets : MonoBehaviour
{
    [SerializeField] private float startingHealth;
    private float health;
    public float Health
    {

        get
        {
            return health;
        }
        set
        {
                       health = value;
            Debug.Log(health);
            if (health <= 0)
            {
                Destroy(gameObject);
            }
        }
    }
    private void Start()
    {
        Health = startingHealth;
    }

    void Update()
    {
        if (health <= 0)
        {
           
            Destroy(gameObject);
        }
    }
```