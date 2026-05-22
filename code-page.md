this is the page where i will keep all the code i used for my game:

``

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




``