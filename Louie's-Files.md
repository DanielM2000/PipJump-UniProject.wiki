# This page shows the code that Louie contributed to the project.

This code was added to the player controller script by Louie.

The system he added was a respawn system that allows the player to respawn after falling off the map.
He also added a system so that the player can pickup items.

 // defaults the score to zero
    
private int score = 0;

    //Used to dectect the FallDetector
    
private Vector3 RespawnPoint;
    
public GameObject FallDetector;

// If the player collides with the fall detector they will respawn either in the previous position or at the last checkpoint.
    private void OnTriggerEnter2D(Collider2D collision)
    {
        if(collision.tag == "FallDetector")
        {
            transform.position = RespawnPoint;
        }
        else if(collision.tag == "Checkpoint")
        {
            RespawnPoint = transform.position;
        }
        else if (collision.tag == "coin")
        {
            score += 1;
            Debug.Log(score);
            collision.gameObject.SetActive(false);
        }
    }